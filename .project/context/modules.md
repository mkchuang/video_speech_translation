# 模組規格索引

> 此檔案由 `/analyze` 初始建立，由 `/planner` 和 `/update-memory` 漸進更新
> 最後更新：2026-06-23
> **容量指引**：每模組摘要限 10 行，詳細規格限 30 行。超過 100 個模組時建議按領域分段索引。

## 模組總覽

> 狀態:以下為 plan-2026-06-23-zh-video-en-dubbing 定義之**規劃模組,尚未實作**(TASK-002…008)。

| 模組 | 目錄 | 行為摘要 | 分析深度 | 最後更新 |
|------|------|---------|---------|---------|
| cli | `src/cli.py` | CLI 入口、參數、進度,串 orchestrator | 📋 規劃 | 2026-06-23 |
| orchestrator | `src/orchestrator.py` | 串接各階段、`state.json` 段級斷點、依 `EngineErrorKind` 重試/中止/降級 | 📋 規劃 | 2026-06-23 |
| media_io | `src/media_io.py` | ffmpeg:抽音/正規化/atempo/concat/mux | 📋 規劃 | 2026-06-23 |
| segmenter | `src/segmenter.py` | VAD 切 20–60s 自然段(只切靜音 ≥`silence_min`)、產絕對時間軸 manifest | 📋 規劃 | 2026-06-23 |
| engines.qwen_livetranslate | `src/engines/qwen_livetranslate.py` | WebSocket 逐段、自我克隆、熱詞、回 `TranslateResult` | 📋 規劃 | 2026-06-23 |
| aligner | `src/aligner.py` | 段長比對、atempo±20%、`cumulative_drift` 控制 | 📋 規劃 | 2026-06-23 |
| config | `src/config.py` | YAML 設定 + 熱詞 + API key(env) | 📋 規劃 | 2026-06-23 |

> 分析深度：📋 規劃（/planner 定義,未實作）| 📋 摘要（/analyze 產出）| 📖 詳細（/planner 深入分析後）

---

## 資料流拓撲

> 描述系統主要資料流路徑，由 /analyze 第二層掃描產出。
> 嵌入式影音系統應重點描述：影像幀/音訊幀的產出 → 處理 → 分發 → 輸出路徑。

### 影像資料流
```
input.mp4 video track → (不處理,passthrough) → mux 時沿用原畫面 → output_en_dubbed.mp4
（畫面長度不可改;只調整音訊對齊）
```

### 音訊資料流（核心管線）
```
input.mp4
 → media_io.extract_audio (16k mono normalize) → audio_src.wav
 → segmenter (VAD, 20–60s, 只切靜音) → segments.json (絕對時間軸 manifest)
 → [逐段循序,不並發]
      engines.translate_segment (WebSocket; zh→en; frequency:always 自我克隆; corpus.phrases 熱詞)
        → seg_NNN_en.wav  (斷點:已存在則跳過)
      aligner.fit (atempo ±20%; 絕對 start; cumulative_drift) → seg_NNN_aligned.wav
 → media_io.assemble (依絕對 start + 段間靜音) → audio_en.wav
 → media_io.mux (原 video + audio_en) → output_en_dubbed.mp4
state.json：各段狀態 + 輸入 hash + atempo/overflow/cumulative_drift/tokens_used
```

### 佇列拓撲
| 佇列名稱 | 生產者 | 消費者 | 深度 | 丟幀策略 |
|----------|--------|--------|------|---------|
| [名稱] | [模組] | [模組] | [N 幀] | [丟舊/丟新/阻塞] |

---

## 線程架構

> 描述系統的線程模型，由 /analyze 第二層掃描產出。
> 重點：獨立 thread 的職責、排程策略、同步機制、CPU 親和性。

| 線程名稱 | 入口函數 | 職責 | 排程策略 | CPU 親和性 | 同步機制 |
|----------|---------|------|---------|-----------|---------|
| [名稱] | [函數] | [一句話] | [SCHED_RR/FIFO/OTHER] | [CPU N] | [barrier/mutex/cond/queue] |

### 線程啟動順序
```
[啟動順序圖或 barrier 同步描述]
```

### 關鍵同步點
- [描述 thread 間的關鍵同步邏輯，如 barrier 統一啟動、mutex 保護的共享資源]

---

## 模組詳細規格

### [模組名] — [一句話描述]

**行為摘要**：[模組做什麼，2-3 句話]

**關鍵介面**：
- `function_name()` — [說明]

**依賴**：
- 上游：[提供資料給本模組的模組]
- 下游：[本模組提供資料的模組]
- 共享資源：[共享的 buffer、queue、IPC]

**約束**：
- [記憶體/即時性/併發/硬體依賴]

**最後分析**：2026-06-23 by [/analyze | /planner]

---
*此檔案為漸進式累積，不需要一次填完所有模組*
*被 /planner 觸及的模組會自動補充詳細規格*
