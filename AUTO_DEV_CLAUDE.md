# 自動化開發流程（Claude Code Develop）

> 目的：用 Claude Code CLI 負責 develop / fix、Codex CLI 負責 code review / post-arbitration update-memory、Codex app 負責仲裁與 commit/push。
> 原則：每個 CLI 階段都必須在同一個 session 內先執行 `adf.load-memory`，再執行該階段 action。

## Inputs

| 參數 | 必填 | 說明 |
| --- | --- | --- |
| `TASK_ID` | yes | 例如 `TASK-030` |
| `MAX_REVIEW_LOOPS` | no | 預設 `5`，超過後停止並交由 Codex app 仲裁 |
| `TARGET_BRANCH` | no | 預設目前 branch |
| `REMOTE` | no | 預設 `origin` |
| `COMMIT_AFTER_TASK` | no | 預設 `true`；每個 task review pass 後由 Codex app commit |
| `PUSH_AFTER_COMMIT` | no | 預設 `ask-once`；可為 `true` / `false` / `ask-once` |
| `TASK_REVIEW_FOCUS` | no | 本 task 的 2–5 個高風險驗收點；review prompt 只補 task-specific focus，不重寫 `adf.code-review` 通用規則 |

## Run Policy

Codex app 在啟動一批自動化 task 前，先建立本輪 run policy，並取得使用者對本輪 policy 的明確確認。這是一次性的批次決策，不應每個 task 都要求使用者手動確認。

| 項目 | 預設 | 說明 |
| --- | --- | --- |
| Working tree policy | clean-required | 啟動 task 前必須自動檢查 working tree；乾淨則自動繼續 |
| Commit policy | `COMMIT_AFTER_TASK=true` | 每個 task review pass 並通過 Codex app 仲裁後自動 commit |
| Push policy | `PUSH_AFTER_COMMIT=ask-once` | 本輪第一次需要 push 前詢問一次；使用者選擇套用到本輪後續 task |
| Claude Code model policy | use-user-config | 不在 CLI command 指定 `--model` / `--effort` / `--fallback-model`；模型與 reasoning effort 以 Claude Code user/project settings 為準 |

Codex app 必須在本輪回報中明確記錄：

```text
Run policy:
- TASK_ID / task sequence:
- Claude Code model source: user/project Claude settings
- COMMIT_AFTER_TASK:
- PUSH_AFTER_COMMIT:
- TARGET_BRANCH:
- REMOTE:
```

若使用者尚未確認本輪 run policy，Codex app 必須先回報 policy 並等待確認，不得啟動 Claude Code develop、commit 或 push。使用者確認後，後續 task 可依同一 policy 自動推進；若最新使用者訊息要求暫停、不要 commit、不要 push 或改變 task scope，必須以最新訊息為準。

長時間運作或 context 恢復後，Codex app 必須先重新讀取本輪 run policy、`AUTO_DEV_CLAUDE.md` 與最新使用者訊息，再繼續後續動作。若 run policy 遺失或與最新使用者訊息衝突，必須停止並詢問；若 policy 明確且 working tree 乾淨，繼續自動執行，不做每 task 人工確認。

## Pipeline

### 0. Preflight: Codex App 工作樹仲裁

啟動任何 task 前，Codex app 必須自動執行：

```bash
git status --short
git diff --name-only
git diff --cached --name-only
git ls-files --others --exclude-standard
```

啟動條件：
- working tree 乾淨：自動繼續，不詢問使用者。
- working tree 不乾淨，但所有變更都屬於目前 task 的 review/fix loop：自動繼續，不詢問使用者。
- working tree 不乾淨且包含 out-of-scope 或來源不明變更：停止，不得啟動 Claude Code develop。
- staged changes 一律視為 blocker，除非使用者明確說這些 staged changes 是本 task 的基準。

若 preflight 停止，Codex app 只在此時詢問使用者要採取哪個處理方式：commit、stash、保留並隔離、或放棄本輪自動化。不得默默把未提交變更帶入下一個 task。

### 1. Develop

```text
Claude Code CLI:
  one session:
    /adf.load-memory
    /adf.develop TASK_ID
```

實際 CLI 範本：

```bash
(
  cd "$WORKSPACE" &&
  claude -p \
    --dangerously-skip-permissions \
    --output-format text \
    "請依序在同一個 session 內執行 /adf.load-memory 與 /adf.develop $TASK_ID。請依 $TASK_ID scope 實作與驗證。Memory Bank 僅可寫入必要 durable 進度或風險，不得在 Codex app 仲裁與最終驗證前宣告 $TASK_ID final completed。只處理 $TASK_ID scope 內的檔案；不要建立或修改 out-of-scope 檔案。完成後請回報修改檔案與驗證結果。"
)
```

要求：
- Claude Code develop/fix 不在 CLI command 指定 `--model`、`--effort` 或 `--fallback-model`，避免覆蓋 user/project Claude settings；若需要確認模型，先讀取 Claude Code settings 或執行 `claude --version` / `claude doctor`，不得自行替換。
- 禁止 silent model downgrade：若 Claude Code 使用者設定的模型不可用、quota / provider / auth 失敗，Codex app 必須停止並回報，不得自動改用較低能力模型或其他 provider。
- `adf.develop` 可依 command 規範寫入必要 durable 進度或風險，但 final completed / final verification / residual risk 由 Codex app 仲裁通過後的 `adf.update-memory` 統一寫入。
- 只處理 `TASK_ID` scope 內的檔案。
- 不得刪除、覆蓋或 stage out-of-scope user files。
- Claude Code non-interactive custom command 可能需超過 60 秒完成；Codex app 應持續監控，不得因短 timeout 無輸出便判定失敗或重複啟動同一 task。
- Develop 完成後，Codex app 必須立刻檢查 `git status --short`、`git diff --name-only`、`git ls-files --others --exclude-standard`，若發現 out-of-scope 變更，停止 review 並仲裁。
- Codex app 必須記錄本 task 的 allowed file set（來自 active plan 的影響檔案、實際必要新增檔案與 Memory Bank durable 更新），供後續 resume / dirty tree 判斷。

### 2. Review

```text
Codex CLI:
  one session:
    $adf.load-memory
    $adf.code-review TASK_ID
```

實際 CLI 範本：

```bash
codex exec -C "$WORKSPACE" \
  -s danger-full-access \
  --dangerously-bypass-approvals-and-sandbox \
  "請依序在同一個 session 內執行 \$adf.load-memory 與 \$adf.code-review $TASK_ID。

審查目前 git working tree 的 $TASK_ID 未提交變更。
請務必涵蓋 tracked diff、untracked files，以及新增/修改檔案。
本次特別關注：${TASK_REVIEW_FOCUS:-依 TASK_ID 的 acceptance criteria 與本次 diff 中最高風險資料流判斷。}

只做 review，不修改檔案、不 stage 檔案。
最後必須明確輸出 REVIEW PASS 或 REVIEW FAIL。"
```

Review prompt 原則：
- 不重複 `adf.code-review` 已定義的通用分級與審查規則，避免 prompt 過長導致 reviewer session 不收斂。
- 保留硬約束：review-only、不修改/不 stage、涵蓋 tracked/untracked/new files、必須輸出 `REVIEW PASS` 或 `REVIEW FAIL`。
- `TASK_REVIEW_FOCUS` 只放 task-specific acceptance criteria、資料流、安全性或 regression 高風險點；建議 2–5 條，避免塞完整設計文件。

Review output 必須包含明確結論：

```text
REVIEW PASS
```

或：

```text
REVIEW FAIL
```

Findings 必須分級：
- `Critical`：阻擋 commit，必修
- `Major`：阻擋 commit，必修
- `Minor`：可由 Codex app 仲裁是否修
- `Suggestion`：不阻擋

### 3. Review Fail Loop

若 Codex review fail：

```text
Claude Code CLI:
  one session:
    /adf.load-memory
    /adf.develop <fix Critical/Major review findings for TASK_ID>
```

實際 CLI 範本：

```bash
(
  cd "$WORKSPACE" &&
  claude -p \
    --dangerously-skip-permissions \
    --output-format text \
    "請依序在同一個 session 內執行 /adf.load-memory 與 /adf.develop，修正 $TASK_ID code review findings。只修 Critical/Major blockers；只允許修改 $TASK_ID scope 內檔案與必要 Memory Bank durable 狀態；不得在 Codex app 仲裁與最終驗證前宣告 $TASK_ID final completed；不要修改、刪除或 stage out-of-scope user files。完成後請回報修改檔案與驗證結果。"
)
```

然後回到 **2. Review**。

中止條件：
- Review loop 次數超過 `MAX_REVIEW_LOOPS`
- Codex review 未輸出 `REVIEW PASS` / `REVIEW FAIL`
- Claude Code develop / fix 修改 out-of-scope 檔案且無法安全分離
- Working tree 出現非本 task 的 staged changes

### 4. Review Pass

若 Codex CLI review pass，先進入 Codex app 仲裁與驗證，不得立刻 update Memory Bank 或 commit。

### 5. Codex App 仲裁與驗證

```text
Codex app:
  仲裁與驗證總控:
    - 檢查 TASK 驗收標準
    - 檢查 working tree 與變更 scope
    - 判斷 Codex CLI review 結論是否可信
    - 決定 Minor / Suggestion 是否需要回修
    - 補跑最小有效驗證
    - 必要時使用 Playwright / browser-use 做 E2E 或瀏覽器驗證
    - 決定是否進入 update-memory 與 commit/push
```

仲裁責任：
- 確認 Claude Code develop 是否真的完成 `TASK_ID`
- 確認 review 實際涵蓋 tracked diff 與 untracked files；若 reviewer 只看 `git diff` 而漏看新增檔案，該 review 結論不得直接採信。
- 確認 Codex review 是否明確輸出 `REVIEW PASS` 或 `REVIEW FAIL`
- Review fail 時整理 Critical/Major findings，交回 Claude Code develop/fix 修正
- Review pass 時仍要抽查 acceptance criteria 與變更 scope
- 若仍有 unresolved Critical / Major finding，或 `MAX_REVIEW_LOOPS` 超過後仍未修完 Critical / Major，**不得 commit**
- 發現驗證不足、scope 污染或 review 結論不可信時，中止 commit 並回到 fail loop

驗證責任：
- 依 `TASK_ID` 的 acceptance criteria 補跑 targeted verification
- 對 schema / API / UI / E2E 等高風險項目做二次確認
- 前端或端到端流程有變更時，啟動服務並做 browser 驗證
- 驗證命令與結果需在最終回報中摘要

驗證環境 fallback：
- 預設依一般 sandbox / CLI 環境執行驗證；不得因測試卡住而直接略過或宣告通過。
- 若 pytest 在 sandbox 內因 `aiosqlite.connect()` / SQLite async I/O 行為卡住，可改用專案 venv 執行，例如 `.venv/bin/python -m pytest ...`。
- 這是測試執行環境 fallback，不代表程式邏輯已自動通過；Codex app 必須確認 hang 現象與 task diff 無直接因果關係。
- 使用 fallback 時，Codex app 仲裁必須在最終回報中記錄 sandbox hang 現象、實際 fallback command、focused/full tests 範圍與結果。
- 若無法取得可接受的 fallback 驗證結果，或無法判斷 hang 是否為環境問題，不得進入 update-memory / commit。

E2E 適用時機：
- 前端 UI / browser workflow 有變更
- API 端到端流程有變更
- TASK 驗收標準明確要求 E2E

### 6. Update Memory

若 Codex CLI review pass 且 Codex app 仲裁 / 補驗證通過：

```text
Codex CLI:
  one session:
    $adf.load-memory
    $adf.update-memory
```

實際 CLI 範本：

```bash
codex exec -C "$WORKSPACE" \
  -s danger-full-access \
  --dangerously-bypass-approvals-and-sandbox \
  "請依序在同一個 session 內執行 \$adf.load-memory 與 \$adf.update-memory。背景：$TASK_ID 已完成 Codex CLI code review，REVIEW PASS，Critical/Major 無 blocker，且 Codex app 仲裁與補驗證已通過。請更新 Memory Bank，只記 durable 狀態、驗證結果、殘留風險與下一步；不要寫入冗長流水帳。"
```

要求：
- Memory Bank 只記 durable 狀態、驗證結果、殘留風險與下一步。
- 不寫入冗長操作流水帳。
- `adf.update-memory` 完成後，Codex app 必須重新檢查 `git status --short`、`git diff --name-only`、`git ls-files --others --exclude-standard`，確認 Memory Bank 更新仍在 allowed file set 內。

### 7. Commit And Optional Push

```text
Codex app:
  final scope check -> 精準 stage -> commit -> optional push
```

Stage 規則：
- 禁止使用 `git add .`
- 只 stage `TASK_ID` scope 內檔案
- 可 stage 對應的 `.project/design/*` 與 `.project/memory/*` durable 更新
- 不 stage out-of-scope untracked files

Final scope check：
- `git status --short`
- `git diff --name-only`
- `git diff --cached --name-only`
- `git ls-files --others --exclude-standard`
- 確認 tracked / untracked / Memory Bank 變更都在 allowed file set 內
- 確認 latest user message 沒有要求暫停、不要 commit 或不要 push

Commit 前檢查：
- `git diff --cached --check`
- `git status --short`
- `git diff --cached --name-only`
- `git ls-files --others --exclude-standard`
- 最小有效驗證已通過
- Codex review 結論為 `REVIEW PASS`
- commit message 使用專案規範
- 最新使用者訊息沒有要求暫停、不要 commit 或不要 push

Commit message 格式：

```text
feat(scope): 簡短描述

Co-authored-by: <Agent Name> (<model-or-runtime>)
```

Push policy：
- `PUSH_AFTER_COMMIT=false`：commit 後停止，不 push。
- `PUSH_AFTER_COMMIT=true`：commit 後 push 到 `REMOTE/TARGET_BRANCH`。
- `PUSH_AFTER_COMMIT=ask-once`：本輪第一次需要 push 前詢問一次；使用者選擇套用到本輪後續 task。

## Safety Rules

- Memory Bank 與 Design 是 repo-local source of truth。
- 每次 CLI action 都必須在同一 session 內先 load memory。
- Claude Code develop / fix 使用 `cd "$WORKSPACE" && claude -p --dangerously-skip-permissions --output-format text "..."`，確保工作目錄、非互動輸出與權限模式明確；模型與 reasoning effort 由 user/project Claude settings 控制，Codex app 不得在 CLI command 中覆蓋 `--model` / `--effort` / `--fallback-model`。
- 禁止 silent model downgrade；若使用者設定的 Claude Code 模型不可用，停止並回報，等待使用者決定。
- Codex CLI 使用 `codex exec -C "$WORKSPACE" -s danger-full-access --dangerously-bypass-approvals-and-sandbox`，避免 approval/sandbox 阻擋自動流程。
- Claude Code prompt 使用 `/adf.*` custom commands；Codex CLI prompt 內的 `\$adf.*` 必須 escape `$`，避免 shell 提前展開。
- Codex app 是最終仲裁者，不讓 develop agent 直接 commit/push。
- Codex app 啟動 task 前必須跑 preflight；working tree 乾淨時自動繼續，不要求使用者每個 task 手動確認。
- 長時間運作、resume 或 context 壓縮後，Codex app 必須重新讀取最新使用者訊息與 run policy；若發現衝突，以最新使用者訊息為準。
- 不自動刪除 user-owned 或 out-of-scope 檔案。
- 若 task scope、review finding 或 working tree 邊界不清楚，停止並回報仲裁。
