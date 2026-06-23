# 專案全貌 - Project Overview

> 此文件描述專案的靜態資訊,較少變動
> 最後更新：2026-06-23（由 /adf.design 初始化,引擎決策已定案）

## 🎯 專案簡介

### 專案目標
將**中文語音影片離線轉為英文配音版本**的 CLI 批次工具。輸入一支約 1 小時、
中文語音、無人臉特寫的影片,輸出**英文人聲配音**(非字幕)的同畫面影片,
並**保留原講者音色**(聽起來像本人在講英文),音畫大致同步、不發生明顯漂移。

核心價值:以**離線批次編排**逐段呼叫雲端 realtime 引擎,讓長影片的配音在
**音色一致性、專有名詞正確性、時間軸貼合**三者間取得平衡。
(備註:離線體現在「我們的 CLI 編排層」 — 自行分段、循序處理、可斷點;
底層引擎呼叫為 realtime WebSocket。Qwen 產品線中音色克隆與熱詞**僅 realtime 模型支援**,
故引擎選 realtime,而非 File mode。)

### 核心功能
- **功能 1 — 影片音訊抽取與封裝**:以 ffmpeg demux 分離音/視訊軌,正規化音訊,
  最後將合成英文音軌 mux 回原始畫面。
- **功能 2 — 自然段落分段**:依語音活動/靜音偵測將整支影片切成**大段**(非逐句),
  段內保連貫、產生對齊用時間軸。
- **功能 3 — 雲端翻譯+音色克隆配音**:循序逐段送 `qwen3.5-livetranslate-flash-realtime`
  (WebSocket,**只送音軌不送視訊**),中翻英並以 `enable_voice_clone=true` +
  `voice_clone_options.frequency=always` **從來源語音自我克隆**保留原講者音色,
  以 `translation.corpus.phrases` 熱詞鎖定專有名詞/產品型號。**不並發**(保音色一致、防漂移、無需求速度)。
- **功能 4 — 時間軸對齊**:比對英文段時長與原段時長,過長段以 ffmpeg `atempo`(±20% 內)
  微調語速貼回時間軸;以絕對時間軸對齊避免長影片誤差累積。

### 目標用戶
需要把中文影片內容(教學、產品介紹、演講)快速產出英文配音版的個人/小團隊。
具技術背景、可操作 CLI、能提供專有名詞熱詞表;內容為公開、非機密,接受雲端處理。

### 專案範圍
- **包含**:離線批次處理本地影片檔、zh→en 配音、音色克隆、熱詞、段落級時間軸對齊、
  CLI 介面、斷點/快取(降低 1hr 影片重跑成本)。
- **不包含**(本期非目標):
  - 即時/串流翻譯(本案為離線 File mode)。
  - 字幕為主要產物(可作 Phase 4 選配輸出,非核心)。
  - 對嘴(lip-sync)與改變畫面長度(畫面不動,僅調整音訊)。
  - 多語言互譯矩陣(本期聚焦 zh→en)。
  - GUI / Web 服務 / 邊緣裝置部署。

## 🏗️ 系統架構

### 整體架構
```
輸入影片 (1hr, 中文語音)
      │
      ▼
┌──────────────┐   ffmpeg demux / 音訊正規化
│ media_io     │ ───────────────────────────────► extracted_audio.wav
└──────────────┘
      │
      ▼
┌──────────────┐   VAD / 靜音偵測,切自然大段
│ segmenter    │ ───────────────────────────────► segments.json (時間軸)
└──────────────┘
      │
      ▼
┌──────────────┐   qwen3.5-livetranslate-flash-realtime (WebSocket)
│ translator   │   循序逐段;只送音軌;zh→en
│ (engine      │   + 自我克隆(frequency:always) + 熱詞(corpus.phrases)
│  adapter)    │ ───────────────────────────────► seg_NNN_en.wav (逐段)
└──────────────┘
      │
      ▼
┌──────────────┐   段長比對 → ffmpeg atempo (±20%) → 絕對時間軸貼回
│ aligner      │ ───────────────────────────────► aligned_en_audio.wav
└──────────────┘
      │
      ▼
┌──────────────┐   原 video + 英文音軌 mux
│ media_io     │ ───────────────────────────────► output_en_dubbed.mp4
└──────────────┘

(orchestrator 串接全程;每階段產物落地於 work dir,支援快取/斷點續傳)
```

### 核心模組

| 模組 | 功能 | 技術 | 狀態 |
|------|------|------|------|
| cli | 參數解析、進度顯示、設定載入 | Python (typer/click) | ⚫ 未開始 |
| orchestrator | 串接各階段、狀態管理、重試、快取/斷點 | Python | ⚫ 未開始 |
| media_io | demux/mux、音訊正規化、ffmpeg 語速調整 | ffmpeg / ffmpeg-python | ⚫ 未開始 |
| segmenter | 自然段落切分(20–60s,只切靜音不切句)、產生對齊時間軸 | VAD (silero-vad/webrtcvad) | ⚫ 未開始 |
| translator (engine adapter) | WebSocket 循序逐段呼叫、自我克隆、熱詞、只送音軌 | qwen3.5-livetranslate-flash-realtime | ⚫ 未開始 |
| aligner | 段長比對、atempo 決策、絕對時間軸防漂移 | ffmpeg atempo + 自訂邏輯 | ⚫ 未開始 |
| config | 熱詞表、語言、音色、語速上限等設定 | yaml/pydantic | ⚫ 未開始 |

### 設計模式
- **Pipeline / 階段化處理**:各階段輸入輸出明確,中間產物落地,利於除錯與續跑。
- **Engine Adapter**:translator 以介面抽象雲端引擎,日後可替換/增加供應商(本期僅 Qwen)。
- **冪等 + 快取**:以工作目錄產物為斷點,1hr 影片中途失敗可從段落級恢復。

### 通訊機制
- 模組間以**工作目錄中間產物 + 結構化 manifest(segments.json)** 傳遞,而非單一記憶體流。
- 與雲端引擎為 **WebSocket realtime session**,循序逐段送出音軌、收回逐段英文音訊 chunk。
  (分段同時受 session 時長上限驅動 — 待 planner 查證確切上限。)

## 🔧 技術上下文

詳見 `.project/context/tech-stack.md`。摘要:
- **語言**:Python 3.11+
- **媒體處理**:ffmpeg(demux/mux/atempo)
- **雲端引擎**:阿里雲 Model Studio — `qwen3.5-livetranslate-flash-realtime`(WebSocket,自我克隆+熱詞;只送音軌)
- **平台**:macOS / Linux CLI,離線批次,需網路呼叫雲端

## 📂 目錄結構（規劃，待 planner 細化）

```
video_speech_translation/
├── src/
│   ├── cli.py                 # CLI 入口
│   ├── orchestrator.py        # 流程串接/狀態
│   ├── media_io.py            # ffmpeg demux/mux/atempo
│   ├── segmenter.py           # VAD 分段
│   ├── engines/
│   │   └── qwen_livetranslate.py  # engine adapter
│   ├── aligner.py             # 時間軸對齊
│   └── config.py              # 設定/熱詞
├── tests/
├── .project/                  # ADF Memory Bank / Design / Context
└── ...
```

## 🚦 Phase Roadmap（全專案）

> Phase 1 僅為 roadmap 第一段,不取代整體 baseline。

- **Phase 0 — 引擎技術驗證 spike**(進 Phase 1 前)
  用**任意中文語音樣本**(不需特定素材)驗證 realtime 引擎關鍵未知數:session 最長時長、
  能否快於即時、`frequency:always` 段間音色一致性、`corpus.phrases` 熱詞生效、zh→en 音訊輸出、計費實測。
  「聽起來像本人」的主觀保真度留待首次跑真實影片(或其前 1–2 分鐘)時判斷。
- **Phase 1 — 端到端打通 (MVP)**
  以最簡路徑驗證 pipeline:CLI → ffmpeg demux(只取音軌)→ 簡單分段 → 循序逐段呼叫
  realtime 引擎(開自我克隆)→ 直接拼接 → mux 輸出可播放的英文配音影片。目標:跑通、可播、音色像本人。
- **Phase 2 — 品質核心**
  VAD 自然段落分段(20–60s,只切靜音)、熱詞鎖定專有名詞、段間上下文防漂移、音色一致性調校。
- **Phase 3 — 對齊與穩定**
  時間軸對齊 + ffmpeg `atempo` 語速微調、絕對時間軸防漂移、快取/斷點續傳、
  雲端成本與速率/檔案大小控制。
- **Phase 4 — 打磨**
  設定檔與熱詞表管理、批次多檔、日誌/進度、完整錯誤處理、(選配)雙語字幕輸出。

## ⚠️ 主要風險與未決問題

> 引擎選型風險已收斂(2026-06-23 查證定案):確認用 `qwen3.5-livetranslate-flash-realtime`,
> 自我克隆(`enable_voice_clone`/`frequency:always`)、熱詞(`corpus.phrases`)、zh→en 音訊輸出皆為官方支援。

1. **Realtime session 限制與 wall-clock**:單一 session 最長時長、能否**快於即時**灌資料、並發上限,
   尚待查證;若僅 1x,1hr 影片至少跑 1hr(已接受不並發)。→ Phase 0 spike 量測。
2. **自我克隆段間一致性**:`frequency:always` 逐段自我克隆,單講者理論上穩定但需實測;
   若段間音色飄,fallback 為「事先註冊固定 voice id」。→ Phase 0 spike 驗證。
3. **realtime 餵錄製檔的 lookahead 品質**:latency 優化模型對長句的未來上下文可能較少,需聽測長句翻譯品質。
4. **中翻英變長導致對齊困難**:英文普遍較中文長,±20% `atempo` 可能不足;需 fallback
   (允許段間靜音吸收、容忍漂移上限),畫面長度不可改。
5. **長影片漂移累積**:必須以**每段絕對 start 對齊**,不可相對拼接。
6. **音色克隆合規**:即便內容公開,克隆人聲仍有授權/合規考量,需確認使用情境。
7. **雲端成本**:音訊每秒 12.5 tokens(輸入+輸出);只送音軌避開 video frame token。
   1hr 影片粗估 in+out ≈ 2×3600×12.5 ≈ 9 萬 tokens,USD 單價待查 Model list。
8. **ffmpeg atempo 串接音質**:超出單次倍率範圍需串接,留意音質劣化。
9. **熱詞表**:做成外部 config 檔(yaml/json),**初始可空、發現誤譯再漸進增補**;格式為 `corpus.phrases` 來源→目標 key-value。
10. **失敗恢復**:1hr 跑到一半失敗的斷點續傳機制(段落級冪等)。

---
*此文件為專案靜態資訊*
*由 `/adf.design` 生成,後續細部實作規劃交給 `/adf.planner`*
*更新頻率：低（專案結構變更時）*
