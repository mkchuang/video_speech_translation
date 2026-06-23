# 技術棧定義

> **用途**：定義專案使用的技術棧，供 AI agent 理解技術約束
> **填寫時機**：`adf.design` 初始化專案時
> **引用者**：所有 agent（透過 CLAUDE.md 引用）
> **最後更新**：2026-06-23（/adf.design 初始化）

---

## 程式語言

| 語言 | 版本 | 用途 |
|------|------|------|
| Python | 3.11+ | 主要;CLI、流程編排、雲端 API 整合、ffmpeg 編排 |

## 框架與函式庫

| 名稱 | 版本 | 用途 |
|------|------|------|
| ffmpeg | 系統安裝 (建議 6.x+) | demux/mux、音訊正規化、atempo 語速調整 |
| ffmpeg-python 或 subprocess | TBD | 以 Python 驅動 ffmpeg |
| dashscope (阿里雲 SDK) / WebSocket client | TBD | 呼叫 realtime 引擎(WebSocket session) |
| VAD 套件 (silero-vad / webrtcvad) | TBD | 語音活動偵測,自然段落切分(20–60s) |
| typer 或 click | TBD | CLI 介面 |
| pydantic / PyYAML | TBD | 設定與熱詞表管理 |

> 版本標 TBD 者於 `/adf.planner` 鎖定。

## 建置工具

| 工具 | 版本 | 用途 |
|------|------|------|
| pip / uv | TBD | 套件管理 |
| pytest | TBD | 測試 |
| ruff | TBD | Lint / 格式化 |

## 目標平台

- **執行環境**：macOS / Linux CLI（離線批次,執行時需網路呼叫雲端引擎）
- **硬體約束**：無嚴格限制;主要瓶頸為網路與雲端速率/成本,非本機算力
- **編譯目標**：不適用（純 Python）

## 外部依賴與服務

| 服務/API | 用途 | 備註 |
|----------|------|------|
| 阿里雲 Model Studio — `qwen3.5-livetranslate-flash-realtime` | zh→en 翻譯 + 自我克隆 + 熱詞 | WebSocket;`enable_voice_clone`/`voice_clone_options.frequency`/`session.voice`、熱詞 `translation.corpus.phrases`、`modalities:["text","audio"]`;計費 12.5 tokens/秒音訊;**只送音軌**(不送 video frame 省成本) |

> 已查證(2026-06-23):音色克隆與熱詞僅 realtime 模型支援,File mode(`qwen3-livetranslate-flash`)僅預設音色、無熱詞,故不採用。
> session 時長上限 / 是否可快於即時 / USD 單價待 Phase 0 spike 確認。

## 技術限制

- 本期僅 zh→en;引擎為 realtime WebSocket,但 **CLI 為離線批次編排**(自行分段、循序逐段、不並發、可斷點)。
- 畫面長度不可變,時間軸對齊僅能調整音訊（atempo 限 ±20% 內,超出需 fallback）。
- 內容為公開、非機密,允許上傳雲端;音色克隆需留意授權/合規。
- 長影片以**段落級絕對時間軸**對齊,避免漂移累積;需支援段落級快取/斷點。

---
*此檔案為靜態技術棧定義，變更技術棧時請同步更新*
