# 架構設計方案 - 中文影片轉英文配音 CLI

> **設計日期**: 2026-06-23
> **作者**: mk-chuang
> **狀態**: approved
> **設計類型**: whole-project（單一 phase 交付）
> **審查**: validate-plan 6 findings(全 WARN);#1/#2/#4/#5 已納入、#2 公式修正、#3 已建 ADR-001（2026-06-23）

## Planning Scope

這是**涵蓋整個 project baseline 的 whole-project implementation plan**。依使用者明確指示,
rollout **不切多個 phase**,以**單一交付 phase** 一次做完;原本 design 的 Phase 0–4 roadmap
在此壓平為「一個 phase 內的有序工作項」。引擎技術驗證(原 Phase 0 spike)收斂為本 phase 的
**第一個工作項(WI-1)**,作為後續實作的前置 gate,而非獨立 phase。

涵蓋模組:`cli` / `orchestrator` / `media_io` / `segmenter` / `engines.qwen_livetranslate` /
`aligner` / `config`(對齊 `project.md` 大框架)。

任務規模:**L**(7 模組、引入新雲端 realtime 串流技術、跨媒體處理與對齊邏輯)。

---

## 需求分析

### 硬約束（不可違反）
- H1 輸入:本地中文語音影片(約 1hr,無人臉特寫);輸出:**英文人聲配音**同畫面影片(非字幕)。
- H2 **保留原講者音色**(聽起來像本人講英文)。
- H3 音畫大致同步,**不可累積漂移**;畫面長度不可改,只能調整音訊。
- H4 引擎用 `qwen3.5-livetranslate-flash-realtime`(僅此模型支援音色克隆+熱詞)。
- H5 **只送音軌**(不送 video frame),循序逐段、**不並發**。
- H6 交付形態:CLI 批次工具;允許雲端處理(內容公開非機密)。

### 軟約束（可協商）
- S1 段長目標 20–60s(可調)。
- S2 atempo 調速 ±20% 內(超出走 fallback)。
- S3 熱詞表初始可空、漸進增補。
- S4 wall-clock ~1x 影片長度可接受(不為速度犧牲音色一致性)。

### 成功標準（驗收）
- [ ] AC1 給定中文 mp4 → 產出可播放的英文配音 mp4(原畫面 + 英文音軌)。
- [ ] AC2 輸出音色主觀「像本人」(以真實影片或其前 1–2 分鐘判斷)。
- [ ] AC3 config 熱詞在輸出中被正確採用(專有名詞/型號不誤譯)。
- [ ] AC4 1hr 影片**片尾累積漂移 < 2s**(以 `state.json` 最後一段 `cumulative_drift` 為準,定義見「對齊與漂移定義」)。
- [ ] AC5 中途中斷後重跑,**已完成段落不重做**(段落級斷點)。
- [ ] AC6 成本與估算量級相符(音訊 12.5 tokens/s,in+out)。

---

## 架構方案

### 模組劃分

| 模組 | 職責 | 依賴 |
|------|------|------|
| `cli` | 參數/設定載入、進度顯示、入口 | orchestrator, config |
| `orchestrator` | 串接各階段、狀態機、斷點/重試 | 全部 |
| `media_io` | ffmpeg:抽音軌、正規化、atempo、concat、mux | ffmpeg |
| `segmenter` | VAD 找靜音、切 20–60s 自然段、產 manifest | VAD lib |
| `engines.qwen_livetranslate` | WebSocket 逐段呼叫、自我克隆、熱詞、收音訊 | dashscope/ws client |
| `aligner` | 段長比對、atempo 決策、絕對時間軸、漂移控制 | media_io |
| `config` | YAML 設定 + 熱詞表 + API key(env) | - |

### 資料流與工作目錄

```
input.mp4
  │ media_io.extract_audio (16k mono, normalize)
  ▼
workdir/audio_src.wav
  │ segmenter.segment (VAD → 靜音切點 → 20–60s)
  ▼
workdir/segments.json   { id, start, end, src_wav }   ← 絕對時間軸 manifest
  │ 逐段循序:
  │   engines.translate_segment(seg.src_wav) ──► seg/seg_NNN_en.wav   (斷點:存在則跳過)
  │   aligner.fit(en_wav, target=seg.dur)    ──► seg/seg_NNN_aligned.wav
  ▼
media_io.assemble (依絕對 start 放置 + 段間靜音) ──► workdir/audio_en.wav
  │ media_io.mux (原 video + audio_en)
  ▼
output_en_dubbed.mp4

workdir/state.json  ← 各段狀態(pending/translated/aligned/done)+ 輸入 hash
```

### 介面草案

```python
@dataclass
class Segment:
    id: int
    start: float          # 原始絕對秒
    end: float
    src_wav: Path

# segmenter
def segment(audio: Path, cfg: SegCfg) -> list[Segment]: ...

# engine adapter（WebSocket 細節封裝於內）
@dataclass
class TranslateResult:
    wav: Path             # 英文音訊
    duration: float       # 輸出音訊秒數
    tokens_used: int      # prompt+completion，供 AC6 成本記錄
def translate_segment(src_wav: Path, cfg: EngineCfg) -> TranslateResult: ...

class EngineErrorKind(Enum):       # orchestrator 依此決定重試/中止/降級
    AUTH        = "non_retryable"  # 金鑰/權限/額度 → abort
    TIMEOUT     = "retryable"      # session timeout/網路抖動 → 段級重試
    RATE_LIMIT  = "retryable"      # 速率限制 → 退避重試
    PARTIAL     = "fallback"       # 部分音訊/協定異常 → 降級預設音色或標記跳過

# aligner
@dataclass
class FitResult:
    wav: Path
    actual_dur: float
    atempo: float
    overflow: float       # 超出 target 的秒數（>0 表需後段吸收）
def fit(en_wav: Path, target_dur: float, cfg: AlignCfg) -> FitResult: ...
```

### 對齊與漂移定義（AC4 量測基準）

每段對齊後重錨到原始絕對 `start`,漂移以 **running overflow** 計,非全程累加:

```
drift_i = max(0, aligned_end_i − next_start_i)     # 僅溢出到下一段起點才算
cumulative_drift = carry：能被段間靜音完整吸收則歸零，否則向後累加
```

`cumulative_drift` 逐段寫入 `state.json`;**AC4 以最後一段的 `cumulative_drift` 為準**。

### 方案 A：每段一個 WebSocket session（**推薦**）

逐段:開 session → 灌該段音軌 → 收 `response.audio.delta` 至 `done` → 關閉 → 落地 `seg_NNN_en.wav`。

- 優點:**輸出↔來源段落為確定性 1:1 對應**,對齊不需引擎時間戳(引擎不提供);斷點粒度天然=段;
  單段必落在 session 時長上限內。
- 缺點:每段有 session 建立開銷;`frequency:always` 逐段各自克隆,一致性依賴「同一講者」假設。

### 方案 B：整檔單一長 session,用 VAD marker 切輸出

連續灌整檔,靠自有 VAD 標記切回輸出。

- 優點:自我克隆連續性最佳;連線數少。
- 缺點:**引擎輸出無時間戳 → 把翻譯後(長度已變)的輸出 chunk 對回原始時間軸不可靠**;
  1hr 逼近 session 上限;斷點困難。

---

## 結構化評估

| 維度 | 權重 | 方案 A | 方案 B | 說明 |
|---|---:|---:|---:|---|
| 對齊確定性(H3) | 35% | 9 | 3 | A 以段為翻譯單位,輸出對回原段窗確定;B 無時間戳難對齊 |
| 斷點/續傳(AC5) | 20% | 9 | 4 | A 段級天然斷點;B 需自管 offset |
| session 上限風險 | 15% | 9 | 4 | A 單段必在上限內;B 1hr 有風險 |
| 音色一致性(H2) | 20% | 7 | 9 | B 連續克隆較穩;A 依賴同講者(可接受,有 fallback) |
| 實作複雜度 | 10% | 7 | 5 | A session 開銷但邏輯直觀 |
| **加權總分** | | **8.4** | **4.6** | |

---

## 推薦方案

**採方案 A（每段一個 session）。** 對齊確定性是 H3 的硬需求,而引擎不提供輸出時間戳,
唯有「一段=一個翻譯單位」才能把變長後的英文音訊確定地塞回原段 `[start,end]`。
音色一致性的弱點以「同講者 + fallback 註冊固定 voice id」覆蓋(見 Open Questions Q2)。

**推薦會改變的條件**:若 WI-1 spike 實測發現 (a) realtime 無法在「短段、快於即時」下穩定回傳,
或 (b) `frequency:always` 段間音色明顯漂移 → 改採「方案 A + 事先註冊固定 voice id」
(仍是 A 的 session 模型,只是 voice 改用註冊 id);若連這也不穩,才退回 B 並自建對齊補償。

---

## 變更差異（Delta）

> 全新專案,以 ADDED 為主;對齊 `.project/context/modules.md`(目前為空索引)。

### ADDED（新增）
| 檔案/模組 | 說明 | 風險 |
|-----------|------|------|
| `pyproject.toml` | 套件與依賴定義(ffmpeg-python/dashscope/vad/typer/pydantic/pytest/ruff) | 🟢 |
| `src/config.py` | YAML 設定 + 熱詞表載入 + API key(env) | 🟢 |
| `src/media_io.py` | extract_audio / normalize / atempo / concat / mux(ffmpeg) | 🟡 |
| `src/segmenter.py` | VAD 靜音偵測 + 20–60s 切段(只切靜音 ≥ `silence_min`)+ manifest 產生 | 🟡 |
| `src/engines/qwen_livetranslate.py` | WebSocket adapter:自我克隆 + 熱詞 + 逐段音訊 | 🔴 |
| `src/aligner.py` | 段長比對 + atempo 決策 + 絕對時間軸 + 漂移控制 | 🔴 |
| `src/orchestrator.py` | 階段串接 + 狀態機 + 斷點/重試 | 🟡 |
| `src/cli.py` | CLI 入口、參數、進度 | 🟢 |
| `config.example.yaml` | 設定樣板(語言、段長、atempo、克隆、空熱詞) | 🟢 |
| `tests/` | 單元(segmenter/aligner/config)+ 整合(小切片)+ engine 契約(mock) | 🟡 |
| `scripts/spike_engine.py` | WI-1 引擎驗證腳本(任意中文樣本) | 🟡 |

### MODIFIED（修改）
| 檔案/模組 | 變更內容 | 影響範圍 | 風險 |
|-----------|---------|---------|------|
| `.project/context/modules.md` | 實作後補各模組摘要 | 文件 | 🟢 |

### REMOVED（移除）
| 檔案/模組 | 原因 | 風險 |
|-----------|------|------|
| (無) | - | - |

### UNCHANGED（有依賴但確認不動）
- ffmpeg(系統外部依賴)— 僅呼叫,不封裝改寫。

---

## 實施計劃（單一 phase，有序工作項）

| # | 工作項 | 變更內容 | 風險 | 驗收方式 | 失敗 fallback |
|---|--------|---------|------|---------|--------------|
| WI-1 | **引擎 spike(前置 gate)** | `scripts/spike_engine.py`:任意中文樣本驗 session 上限、快於即時、`frequency:always` 段間一致性、`corpus.phrases` 熱詞、計費 | 🔴 | spike 報告:能逐段回傳英文音訊 + 克隆穩定 + 熱詞生效;記錄 session 上限/單價 | 改註冊固定 voice id;再不行退方案 B |
| WI-2 | 骨架 + config | `pyproject.toml`/`config.py`/`config.example.yaml` | 🟢 | `pytest` 載入設定/熱詞通過 | - |
| WI-3 | media_io | 抽音軌、正規化、atempo、concat、mux | 🟡 | 對樣本 demux→mux 還原可播 | - |
| WI-4 | segmenter | VAD 切 20–60s、只切靜音、manifest | 🟡 | 只切靜音 ≥ `silence_min`(預設 700ms,可調)的邊界;< 門檻短停頓不切;合成靜音音檔切點符合預期 | 退固定長度切段 |
| WI-5 | engine adapter | 封裝 WI-1 結論:逐段 WebSocket、克隆、熱詞 | 🔴 | mock 契約測試 + 1 次真 API smoke;**回傳 `TranslateResult`(含 tokens_used)**;**定義 `EngineErrorKind`(retryable/non-retryable/fallback)** | 重試/降級預設音色 |
| WI-6 | aligner | 段長比對、atempo±20%、絕對 start、漂移吸收 | 🔴 | 單元測 atempo 數學;超長段以段間靜音吸收;**`cumulative_drift` 依公式逐段寫入且不累積**(AC4) | 容忍 overlap 上限/允許段晚起 |
| WI-7 | orchestrator + 斷點 | 串接、`state.json`、段級冪等、重試 | 🟡 | 中斷重跑不重做完成段(AC5);依 `EngineErrorKind` 分流重試/中止/降級;記錄 `tokens_used`/`cumulative_drift`(AC6/AC4) | - |
| WI-8 | cli + 進度 | 入口、參數、進度條 | 🟢 | `cli input.mp4 -o out.mp4` 跑通 | - |
| WI-9 | 端到端驗證 | 小切片→真實影片(或前 1–2 分鐘) | 🟡 | AC1–AC6 全綠 | - |

依賴序（**真實依賴以下方「實施任務 Breakdown」的 Task 依賴圖為準**;此處為摘要,單一線性鏈會誤導故不使用):
- 可起跑:WI-1(gate) ∥ WI-2
- WI-2 後:WI-3 ∥ WI-4;WI-5 僅需 WI-1+WI-2(**可與 WI-3/4 並行**);WI-6 僅需 WI-3(**不依賴 WI-5**)
- 匯流:WI-7 需 WI-3/4/5/6 → WI-8 → WI-9
- 關鍵路徑:WI-1 → WI-5 → WI-7 → WI-8 → WI-9

---

## 實施任務（Breakdown）

> ⚡ 此章節由 `/adf.breakdown`（task-planner）生成（2026-06-23）
> 📊 總計：9 個 Task | P0: 8 | P1: 1 | P2: 0 | 任務 ↔ WI 1:1 可追溯

### 📊 Task 依賴關係

```
TASK-001(gate)─┐
               ├─► TASK-005 ─────────────┐
TASK-002 ─┬────┘                         ├─► TASK-007 ─► TASK-008 ─► TASK-009
          ├─► TASK-003 ─┬─► TASK-006 ────┘
          └─► TASK-004 ─┘
```

- **關鍵路徑**：TASK-001 → TASK-005 → TASK-007 → TASK-008 → TASK-009
- **可並行**：TASK-002 與 TASK-001 同步起跑;002 後 TASK-003 ∥ TASK-004;TASK-005 可與 003/004/006 並行
- **高風險(🔴)**：TASK-005(WebSocket adapter)、TASK-006(對齊/漂移),建議先寫測試

---

### TASK-001：引擎驗證 spike（gate）

| 欄位 | 值 |
|------|-----|
| 優先級 | P0 | 複雜度 | M(半天) | 依賴 | 無 | 阻擋 | TASK-005 | 狀態 | pending ⚪ | 負責人 | mk-chuang |

**檔案範圍：** `scripts/spike_engine.py`(新增)、`docs/spike-report.md`(新增,結論記錄)

**描述：** 用任意中文語音樣本對 `qwen3.5-livetranslate-flash-realtime` 做最小 WebSocket 呼叫,驗證 Open Questions Q1–Q3。**未過此 gate 不進 TASK-005。**

**驗收標準：**
- [ ] 能開 session→灌一段音軌→收 `response.audio.delta` 至 `done`→存英文 wav 可播
- [ ] `enable_voice_clone` + `frequency:always` 生效;2–3 段克隆音色聽感一致(Q2)
- [ ] `corpus.phrases` 熱詞對指定詞生效
- [ ] 記錄 session 最長時長、能否快於即時、每秒 token 與 USD 單價至 `docs/spike-report.md`(Q1/Q3)
- [ ] 若克隆不穩,記錄 fallback(註冊固定 voice id)可行性結論

---

### TASK-002：專案骨架 + config

| 欄位 | 值 |
|------|-----|
| 優先級 | P0 | 複雜度 | S(1–2h) | 依賴 | 無 | 阻擋 | TASK-003/004/005 | 狀態 | pending ⚪ | 負責人 | mk-chuang |

**檔案範圍：** `pyproject.toml`、`src/__init__.py`、`src/config.py`、`config.example.yaml`

**描述：** 建 Python 專案骨架與依賴;`config.py` 載入 YAML(語言、段長 min/max、`silence_min`、atempo 上下限、overlap 上限、克隆設定、hotwords),API key 由環境變數讀取。

**驗收標準：**
- [ ] `pip install -e .` 成功
- [ ] `pytest` 通過 config 載入/驗證(pydantic)與熱詞解析(允許空)
- [ ] API key 缺失給明確錯誤,不硬編機密

---

### TASK-003：media_io（ffmpeg 封裝）

| 欄位 | 值 |
|------|-----|
| 優先級 | P0 | 複雜度 | M(半天) | 依賴 | TASK-002 | 阻擋 | TASK-006/007 | 狀態 | pending ⚪ | 負責人 | mk-chuang |

**檔案範圍：** `src/media_io.py`、`tests/test_media_io.py`

**描述：** ffmpeg 封裝:`extract_audio`(16k mono normalize)、`atempo`(單檔 ±20%)、`concat`、`mux`(原 video + 新 audio)。

**驗收標準：**
- [ ] 樣本 mp4 抽音→mux 還原,輸出可播且時長一致
- [ ] atempo 1.2 / 0.83 倍輸出時長符合預期(誤差 <1%)
- [ ] mux 後**畫面長度不變**

---

### TASK-004：segmenter（VAD 分段）

| 欄位 | 值 |
|------|-----|
| 優先級 | P0 | 複雜度 | M(半天) | 依賴 | TASK-002 | 阻擋 | TASK-007 | 狀態 | pending ⚪ | 負責人 | mk-chuang |

**檔案範圍：** `src/segmenter.py`、`tests/test_segmenter.py`

**描述：** VAD 偵測靜音,只在 ≥ `silence_min`(預設 700ms)邊界切;段長控制 20–60s,過短合併、過長於最長內部靜音強切;產 `Segment` manifest(絕對 start/end)。可與 TASK-003 並行。

**驗收標準：**
- [ ] 合成音檔(已知靜音位置)切點落在 ≥ `silence_min` 靜音;< 門檻短停頓不切
- [ ] 段長皆落 [min,max],或記錄強切原因
- [ ] manifest start/end 連續且覆蓋全長

---

### TASK-005：engine adapter（WebSocket，方案 A）🔴

| 欄位 | 值 |
|------|-----|
| 優先級 | P0 | 複雜度 | L(1天) | 依賴 | TASK-001/002 | 阻擋 | TASK-007 | 狀態 | pending ⚪ | 負責人 | mk-chuang |

**檔案範圍：** `src/engines/__init__.py`、`src/engines/qwen_livetranslate.py`、`tests/test_engine_contract.py`

**描述：** 依 TASK-001 結論封裝方案 A(每段一 session):送音軌、`enable_voice_clone`/`frequency:always`、`corpus.phrases` 熱詞、`modalities:["text","audio"]`;回傳 `TranslateResult(wav,duration,tokens_used)`;定義 `EngineErrorKind` 錯誤分類。

**驗收標準：**
- [ ] mock WebSocket 契約測試:請求含克隆/熱詞/modalities 參數正確
- [ ] 回傳 `TranslateResult` 含 `tokens_used`
- [ ] `EngineErrorKind` 對 auth/timeout/rate/partial 分類正確
- [ ] 1 次真 API smoke 產出英文 wav
- [ ] 克隆失敗可降級預設音色(Cherry)

---

### TASK-006：aligner（對齊與漂移）🔴

| 欄位 | 值 |
|------|-----|
| 優先級 | P0 | 複雜度 | L(1天) | 依賴 | TASK-003 | 阻擋 | TASK-007 | 狀態 | pending ⚪ | 負責人 | mk-chuang |

**檔案範圍：** `src/aligner.py`、`tests/test_aligner.py`

**描述：** `fit(en_wav,target)`:計算 `atempo=en/target` 並夾在 [0.8,1.2];超出以段間靜音吸收;依「對齊與漂移定義」算 `cumulative_drift`(running overflow);回傳 `FitResult`。

**驗收標準：**
- [ ] atempo 數學單元測(含夾限)正確
- [ ] en 長於 target×1.2 時 atempo=1.2 並記錄 `overflow`
- [ ] `cumulative_drift` 依公式逐段計算;可吸收則歸零
- [ ] 不改畫面長度前提下完成對齊

---

### TASK-007：orchestrator + 斷點

| 欄位 | 值 |
|------|-----|
| 優先級 | P0 | 複雜度 | M(半天) | 依賴 | TASK-003/004/005/006 | 阻擋 | TASK-008 | 狀態 | pending ⚪ | 負責人 | mk-chuang |

**檔案範圍：** `src/orchestrator.py`、`tests/test_orchestrator.py`

**描述：** 串接 demux→segment→(逐段循序:translate→align)→assemble→mux;`state.json` 段級冪等(輸入 hash);依 `EngineErrorKind` 重試/中止/降級;記錄 `tokens_used`/`cumulative_drift`。

**驗收標準：**
- [ ] 中斷後重跑跳過已 `done` 段(AC5)
- [ ] retryable 重試、non_retryable 中止、fallback 降級
- [ ] `state.json` 含每段 atempo/overflow/`cumulative_drift`/`tokens_used`
- [ ] assemble 依絕對 start 放置 + 段間靜音

---

### TASK-008：cli + 進度

| 欄位 | 值 |
|------|-----|
| 優先級 | P1 | 複雜度 | S(1–2h) | 依賴 | TASK-007 | 阻擋 | TASK-009 | 狀態 | pending ⚪ | 負責人 | mk-chuang |

**檔案範圍：** `src/cli.py`、`tests/test_cli.py`

**描述：** typer 入口 `cli input.mp4 -o out.mp4 --config ...`;進度顯示;串 orchestrator。(薄層但在關鍵路徑上。)

**驗收標準：**
- [ ] `cli input.mp4 -o out.mp4` 端到端跑通
- [ ] `--config` 覆寫設定;缺參數有明確提示
- [ ] 顯示段落進度

---

### TASK-009：端到端驗證

| 欄位 | 值 |
|------|-----|
| 優先級 | P0 | 複雜度 | M(半天) | 依賴 | TASK-008 | 阻擋 | 無 | 狀態 | pending ⚪ | 負責人 | mk-chuang |

**檔案範圍：** `tests/test_e2e.py`、`docs/acceptance.md`

**描述：** 小切片 → 真實影片(或前 1–2 分鐘)跑全流程,逐項驗 AC1–AC6。

**驗收標準：**
- [ ] AC1 產出可播英文配音 mp4
- [ ] AC2 音色主觀「像本人」
- [ ] AC3 熱詞生效
- [ ] AC4 片尾 `cumulative_drift` < 2s
- [ ] AC5 斷點續傳有效
- [ ] AC6 成本符估算量級

---

## 測試策略

- **單元**:segmenter 切點(合成靜音音檔)、aligner atempo/漂移數學、config/熱詞載入、state 冪等。
- **契約**:engine adapter 對 mock WebSocket 驗證請求/回應協定(克隆參數、熱詞、modalities)。
- **整合**:1 段真實切片端到端;1 次真 API smoke(WI-1/WI-5)。
- **手動/主觀**:真實影片音色「像本人」、長句翻譯品質、片尾漂移量測。

---

## Rollout / Rollback

- **Rollout**:單一 phase,依 WI-1…WI-9 有序建置;WI-1 為 gate,未過不進 WI-5。
  先小切片驗證 → 再跑真實 1hr 影片。
- **Rollback / 降級**(greenfield 無舊版可退,改以優雅降級覆蓋失敗模式):
  - 克隆失敗 → 退預設音色(Cherry)仍可出片。
  - atempo ±20% 不足 → 段間靜音吸收 → 仍不足則容忍 overlap 上限/段晚起,下一段重新對齊。
  - engine session 失敗 → 段級重試 + 斷點續傳,不毀已完成段。
- **觀測**:每段記錄 atempo、overflow、累積漂移、token 用量到 `state.json`,供事後檢查 AC4/AC6。

---

## 決策與 Open Questions

### 已決策（本輪 + 前幾輪定案）
| 決策 | 選擇 | 理由 |
|------|------|------|
| 引擎 | `qwen3.5-livetranslate-flash-realtime` | 僅此支援克隆+熱詞(見 ADR-001) |
| 輸入 | 只送音軌 | 無人臉,視覺增益低,省 frame token |
| 處理 | 循序逐段、不並發 | 保音色一致、防漂移,無速度需求 |
| 克隆 | `frequency:always` 自我克隆 | 免註冊;單講者一致性可接受 |
| session 模型 | 方案 A:每段一 session | 對齊確定性 + 斷點粒度 |
| 對齊 | 絕對 start + atempo±20% + 靜音吸收 | 漂移不累積 |

### Open Questions（需 WI-1 spike 或使用者確認）
- **Q1（spike）**:realtime session 最長時長?能否快於即時灌資料?→ 影響段長上限與 wall-clock。
- **Q2（spike）**:`frequency:always` 段間音色一致性是否足夠?不足則改註冊固定 voice id。
- **Q3（spike）**:USD 單價(Model list 頁),據以估 1hr 總成本。
- **Q4（使用者）**:熱詞表初始內容(可空,之後漸進加)。

---

*下一步:`/adf.validate-plan` 審查品質,或 `/adf.breakdown` 拆成可執行 TASK。*
*未批准前不進入 `develop`。*
