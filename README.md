# 真人多片段無縫循環數字人主播系統 — 獨立開發方案（Ditto-TalkingHead + TTS 實時驅動）

本文件為**獨立的從零開發實作指南**，詳細說明如何基於 **[antgroup/ditto-talkinghead](https://github.com/antgroup/ditto-talkinghead)** 打造一套支援 **「真人實拍底片輸入 + 無語音全程靜默閉嘴 + 商業 TTS 即時驅動說話 + 多段動作無縫循環 1～2 小時」** 的數字人直播系統。

> **核心原則**：不依賴靜態圖片，不使用局部挖洞重繪（Inpainting）類模型；全程以**真人實拍閉口多段影片**為基礎，結合 **Ditto-TalkingHead（動作空間擴散 + LivePortrait 渲染）** 與 **流式商業 TTS**，達成最接近真人實拍的直播效果。

---

## 1. 系統核心行為規格（MVP 必達目標）

1. **靜默待機狀態（無 TTS 語音）**：
   * 系統持續循環播放真人實拍底片（保留真實皮膚、呼吸、眨眼、點頭、手勢與環境背景）。
   * 嘴巴保持 **100% 真人原畫質閉嘴**（直接原片輸出，不觸發 AI 口型變形，零殘影且極省顯卡算力）。
2. **TTS 說話狀態（收到文字 / 音頻流）**：
   * 商業 TTS 在 100～300ms 內開始流式輸出 **16kHz PCM** 語音塊。
   * 系統將語音塊與當前播放中的真人底片幀送入 **Ditto-TalkingHead 在線流式管線**，即時驅動嘴型、下巴與臉部微表情，融合貼回原影片畫面並同步輸出。
3. **句間短停頓 vs. 播報結束**：
   * **句間換氣（0.2～1.5 秒）**：維持在 Ditto 管線內輸入全 0 靜音塊，嘴唇平滑自然合攏再接下一句。
   * **播報結束（靜音 > 2 秒）**：狀態機平滑切回原生閉口待機片，恢復原片直出。
4. **1～2 小時長時直播穩定性**：
   * 透過**雙緩衝滑動視窗**防止記憶體溢出（OOM），並以**音頻主時鐘（Audio Master Clock）**杜絕長時音畫漂移。

---

## 2. 系統整體架構

```mermaid
flowchart LR
    subgraph Offline["離線準備層（開播前執行一次）"]
        Raw["同機位真人閉口多段影片<br/>(idle / talk_calm / talk_active)"] --> Align["MediaPipe 姿態切點對齊<br/>+ 離線 RIFE 光流橋接片 (0.3s)"]
        Align --> Reg["Ditto AvatarRegistrar<br/>預提取每幀人臉特徵與變換矩陣"]
    end

    subgraph Runtime["實時推流核心（GPU 伺服器）"]
        Console["Web 控制台 / 業務 API<br/>(輸入腳本 / 排程 / 上傳測試音頻)"] --> TTS["商業 TTS 適配層<br/>(火山引擎 / OpenAI / Azure / ElevenLabs)"]
        TTS -->|"16kHz 16-bit Mono PCM 流"| AudioQ["音頻流式緩衝 + 分析器<br/>(25 FPS = 40ms/塊 + VAD/RMS)"]
        Reg --> Scheduler["多片段無縫調度狀態機<br/>(雙緩衝預載 / 錨點切換 / 冷卻防重複)"]
        AudioQ -->|"能量/停頓信號"| Scheduler
        Scheduler -->|"當前底片幀 + 預註冊特徵"| Switch{"是否有語音？"}
        Switch -->|"長靜默 / 無音頻"| Pass["閉口底片原片直出<br/>(零 AI 算力開銷)"]
        Switch -->|"說話 / 短停頓"| Ditto["Ditto-TalkingHead (TensorRT)<br/>HuBERT → Motion DiT → LivePortrait"]
        AudioQ -->|"40ms PCM 塊"| Ditto
        Pass --> Sync["音頻主時鐘同步器 (25 FPS)"]
        Ditto --> Sync
    end

    Sync --> WebRTC["WebRTC / Web 控制台預覽"]
    Sync --> RTMP["FFmpeg RTMP / OBS 直播推流"]
```

---

## 3. 真人底片拍攝 SOP（無縫循環的決定性關鍵）

**不需要錄製 1～2 小時長片**，只需要按以下規範錄製 **總計 3～5 分鐘的短片組合**，系統即可無縫組合出 2 小時不重樣的直播畫面：

### 3.1 錨點姿勢法（Hub-and-Spoke 星狀結構）
1. 先定義一個**標準原點姿勢（Anchor Pose）**：例如雙手自然交疊放在桌前（或身前）、頭部正對鏡頭、肩線放平。
2. **每一段動作影片都必須遵守**：`原點停留 1 秒 → 做自然動作 → 回到原點停留 1 秒`。
3. 建議拍攝清單（25 FPS 或 30 FPS，1080p）：
   * **`idle`（待機微動）**：1～2 段，每段 15～20 秒 —— 保持原點、自然眨眼呼吸與極輕微點頭。
   * **`talk_calm`（平緩講解動作）**：4 段，每段 20～30 秒 —— 溫和點頭、小幅度手勢。
   * **`talk_active`（熱情強調動作）**：3 段，每段 15～25 秒 —— 較明顯舉手、指點、展開手勢。

### 3.2 拍攝 5 條紅線
1. **全程自然閉口微笑**：所有底片嘴唇皆保持自然輕閉（微帶笑意、不緊繃）。
2. **嚴禁遮擋下半臉**：手部、展示商品、麥克風不可經過嘴部與下巴前方。
3. **保持正面平視**：左右轉頭幅度不超過 25°，提詞機或參考點放鏡頭正上方，切勿低頭。
4. **鎖死機位與光線**：三腳架紋絲不動、燈光固定；相機/手機務必**手動鎖定對焦、曝光與白平衡**（關閉自動曝光，防止切段時背景亮度閃爍）。
5. **背景單純無週期移動物**：避免背景有時鐘秒針、反覆走動行人或閃爍螢幕（以免循環切點穿幫）。

---

## 4. 詳細開發實施步驟

### 步驟一：GPU 環境與 Ditto-TalkingHead（TensorRT）部署

#### 硬體要求
| 等級 | 推薦 GPU | 顯存佔用 | TensorRT 速度 | 用途 |
| :--- | :--- | :--- | :--- | :--- |
| 開發驗證 | RTX 3060 12G / RTX 5060 Ti 16G / T4 16G | ~6–8 GB | 20–25 FPS | 單路開發測試 |
| **商用實時（推薦）** | **RTX 4090 (24GB)** / L40S / A10 | ~6–8 GB | **30–50+ FPS** | 24h 穩定直播 / 多路併發 |

#### 環境建置指令（Ubuntu 22.04 + CUDA 12.x）
```bash
# 1. 安裝系統依賴
sudo apt-get update && sudo apt-get install -y ffmpeg git git-lfs libgl1 libglib2.0-0

# 2. 拉取 Ditto-TalkingHead 官方倉庫
git clone https://github.com/antgroup/ditto-talkinghead.git third_party/ditto-talkinghead
cd third_party/ditto-talkinghead

# 3. 建立 Python 環境並安裝依賴（含 TensorRT）
conda create -n ditto python=3.10 -y
conda activate ditto
pip install torch torchvision torchaudio
pip install tensorrt cuda-python opencv-python-headless librosa soundfile einops fastapi "uvicorn[standard]"

# 4. 下載官方權重（中國大陸伺服器可加 HF_ENDPOINT=https://hf-mirror.com）
git lfs install
git lfs clone https://huggingface.co/digital-avatar/ditto-talkinghead checkpoints
```

> **關鍵確認**：若使用 RTX 4090，可直接載入 `checkpoints/ditto_trt_Ampere_Plus/` 的 TensorRT 引擎；若顯卡架構不同（如 RTX 50 系列 Blackwell），請使用倉庫內的 `scripts/cvt_onnx_to_trt.py` 將 ONNX 權重在本機編譯一次為對應架構的 `.engine` 檔，速度即可拉滿。

---

### 步驟二：離線多片段預處理（對齊切點 + 光流橋接 + Ditto 預註冊）

建立離線腳本 `scripts/preprocess_clips.py`，對 `assets/raw_videos/` 中的所有片段執行一次預處理：

1. **統一轉碼**：用 FFmpeg 將所有片段統一轉為 **25 FPS、相同解析度（如 1080×1920 或 1920×1080）、無音軌** 的標準 MP4。
2. **姿態自動對齊切點（Pose Matching）**：
   * 用 MediaPipe 提取每幀上半身（雙肩、手腕、頭中心）關鍵點座標。
   * 計算每段動作片段「開頭 25 幀」與「結尾 25 幀」與 `idle` 原點姿勢的歐氏距離，自動裁掉對不齊的邊緣幀。
3. **離線生成光流過渡橋接片（消除微跳動）**：
   * 禁止使用會產生鬼影的 Alpha 半透明淡入淡出。
   * 若片段 A 尾幀與 `idle`（或片段 B）首幀仍有 1～2 公分微差，用 **RIFE** 光流補幀在兩幀間離線生成 **6～10 幀（0.25～0.4 秒）** 橋接短片存入 `assets/preprocessed/bridges/`，直播切換時順帶播放，**零鬼影且直播時零額外算力消耗**。
4. **Ditto 預註冊快取**：
   * 呼叫 Ditto 的 `AvatarRegistrar.register(source_path="clip.mp4")`（此時內部 `is_image_flag = False`），預先提取該片段每幀的 `source_info`（人臉特徵 `f_s`、3D 關鍵點基準、貼回仿射矩陣 `M_c2o`）並持久化快取。

---

### 步驟三：商業 TTS 流式接入與音頻緩衝（`audio_stream.py`）

設計統一的抽象介面 `BaseTTSEngine`，確保未來可無痛切換任何商業語音服務（推薦：**火山引擎流式 TTS / Azure Speech / OpenAI TTS / ElevenLabs**）：

```python
class BaseTTSEngine(ABC):
    @abstractmethod
    async def synthesize_stream(self, text: str, voice_id: str) -> AsyncIterator[bytes]:
        """流式產出 16kHz, 16-bit, Mono PCM bytes"""
        raise NotImplementedError
```

* **固定節拍切片**：將收到的 PCM 數據寫入環形緩衝佇列（Ring Buffer），渲染循環以 **25 FPS = 每幀 40ms = 640 samples（1280 bytes）** 精準取出。
* **即時能量與停頓分析**：對每個 40ms 音頻塊計算 **RMS 音量** 與 **VAD（語音活動旗標）**：
  * `rms < threshold` 持續 ≤ 1.5s → `SHORT_PAUSE`（繼續餵 0 PCM 給 Ditto 平滑閉嘴）
  * `rms < threshold` 持續 > 2.0s 或佇列清空 → `SILENT`（切回閉口底片原片直出）
  * `rms` 較高區段 → 通知調度器優先切換至 `talk_active` 手勢片段
* **支援打斷（Barge-in）**：收到新插播語音時清空舊緩衝佇列，50ms 內切換至新語音。

---

### 步驟四：多片段無縫調度器（`clip_scheduler.py`）

這是撐起 **1～2 小時不崩潰、不顯機械重複** 的核心模組：

1. **雙緩衝滑動視窗（防 OOM）**：
   * 記憶體中永遠只常駐「**當前正在播放的片段**」與「**下一個預備片段**」（解碼幀 + Ditto 預註冊快取）。
   * 當當前片段播放到倒數 25 幀（剩 1 秒）時，背景執行緒自動預載下一個片段，播完即刻釋放舊片段記憶體。
2. **防重複冷卻機制（Cooldown）**：
   * 維護一個長度為 2～3 的最近播放隊列 `recent_clips`，選片時自動過濾剛播過的片段，讓 8 段素材組合出毫無規律感的 2 小時畫面。
3. **錨點與橋接切換規則**：
   * 正常播完一段 `talk_*` 後，若仍有語音在播 → 經由對應的 0.3s 橋接片（或原點切點）無縫接入下一段 `talk_*`。
   * 若進入長靜默 → 播完當前片段回到原點後切入 `idle` 循環，並跳過 Ditto 推理直接輸出原片。

---

### 步驟五：Ditto 在線流式引擎封裝（`ditto_engine.py`）

封裝 Ditto 官方的 `StreamSDK`（`stream_pipeline_online`）：
1. **初始化一次**：載入 TensorRT 引擎（`wav2feat`、`lmdm`、`warp_network`、`decoder`、`stitch_network`），常駐顯存（~6–8 GB）。
2. **逐幀流式驅動**：
   * 收到 `(frame_bgr, precomputed_source_info, pcm_40ms_chunk)`。
   * 將音頻塊送入 Ditto 音頻滑動視窗 → `Motion DiT` 預測當前幀嘴部與表情增量 → `motion_stitch` 疊加至原底片幀的頭部姿勢 → `LivePortrait` 渲染並羽化貼回原圖 `frame_bgr`。
3. **靜默零消耗旁路**：當狀態機處於 `SILENT`（無 TTS 語音）時，直接返回原始閉口 `frame_bgr`，**GPU 推理負載降至 0%**。

---

### 步驟六：音頻主時鐘同步與雙路輸出（`pipeline.py` + `rtmp_pusher.py`）

1. **音頻主時鐘防漂移（Audio Master Clock）**：
   * 直播 2 小時（180,000 幀）如果只用 `time.sleep(0.04)`，微小誤差會累積成數十秒的嘴型延遲。
   * 必須記錄開播時間 `t0` 與已輸出的總幀數 `N`，嚴格計算目標時間 `t_target = t0 + N / 25.0`；若渲染超前則精準休眠，若偶發卡頓落後超過 2 幀則自動丟棄過期畫面幀追齊音頻時鐘。
2. **雙路推流**：
   * **Web 控制台（WebRTC / `aiortc`）**：提供瀏覽器低延遲即時觀看、輸入文字觸發 TTS、監控當前播放片段與 FPS、一鍵開關推流。
   * **RTMP 直播推流（FFmpeg 子進程雙管道）**：將同步後的 `BGR24` 視訊幀與 `s16le 16kHz` 音頻幀送入 FFmpeg，編碼為 `H.264 (veryfast, zerolatency) + AAC` 推送至 OBS 或直播平台 RTMP 地址，並實作子進程異常退出自動重連。

---

## 5. 建議專案目錄結構

```text
digital-human-ditto-mvp/
├── README.md                       # 本開發方案文檔
├── config/
│   └── scenes.yaml                 # 片段清單、標籤、靜音閾值、TTS 金鑰與 RTMP 配置
├── assets/
│   ├── raw_videos/                 # 原始實拍閉口多片段底片
│   └── preprocessed/               # 預處理快取（Ditto 特徵 + RIFE 橋接短片）
├── scripts/
│   ├── preprocess_clips.py         # 離線預處理：統一幀率 + 切點對齊 + Ditto 預註冊
│   └── build_bridges.py            # 離線 RIFE 光流過渡橋接片生成
├── backend/
│   ├── main.py                     # FastAPI 服務（REST API + WebRTC 信令）
│   ├── core/
│   │   ├── audio_stream.py         # 16kHz PCM 環形緩衝 + VAD / RMS 分析
│   │   ├── clip_scheduler.py       # 雙緩衝多片段無縫調度器（錨點 + 冷卻）
│   │   └── pipeline.py             # 音頻主時鐘 25 FPS 主渲染管線
│   ├── engines/
│   │   ├── ditto_engine.py         # Ditto-TalkingHead (TensorRT) 流式封裝
│   │   └── tts/
│   │       ├── base.py             # 流式 TTS 統一介面
│   │       └── volcengine_tts.py   # 商業 TTS 實作（可替換 OpenAI / Azure / ElevenLabs）
│   └── streaming/
│       ├── webrtc.py               # aiortc WebRTC 音視訊 Track
│       └── rtmp_pusher.py          # FFmpeg RTMP/OBS 推流（含斷線重連）
├── frontend/
│   └── index.html                  # Web 控制台（輸入文稿播報 / 狀態監控 / 推流控制）
└── docker/
    └── Dockerfile.gpu              # CUDA + TensorRT + FFmpeg 部署鏡像
```

---

## 6. MVP 分階段開發與驗收清單

- [ ] **Phase 1 — 素材與環境準備**
  - 按第 3 節 SOP 拍攝 1 段待機片（`idle`）+ 至少 3 段閉口手勢片（`talk`）。
  - 在 GPU 伺服器完成 Ditto-TalkingHead 與 TensorRT 引擎編譯驗證（確認單路 ≥ 25 FPS）。
- [ ] **Phase 2 — 單片「靜默 + TTS 說話」閉環**
  - 跑通：無 TTS 時閉口底片原畫質循環 → 輸入一段文字呼叫商業 TTS → 500ms 內開始對嘴型說話 → 說完平滑合嘴恢復靜默。
- [ ] **Phase 3 — 多片段無縫銜接與長時壓測**
  - 接入雙緩衝調度器與 RIFE 過渡橋接片，確認片段切換無跳幀、無重影。
  - 連續推流至 OBS / RTMP 測試 **2 小時**，驗證記憶體平穩無洩漏、音畫零漂移。
- [ ] **Phase 4 — 直播業務擴展（選配）**
  - 接入腳本排程輪播、彈幕/LLM 實時打斷回覆、多主播底片切換。
