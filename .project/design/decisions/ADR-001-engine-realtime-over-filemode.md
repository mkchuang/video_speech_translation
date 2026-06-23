# ADR-001：採用 realtime 模型而非 File mode 作為翻譯配音引擎

> **狀態**: accepted
> **日期**: 2026-06-23
> **關聯**: plan-2026-06-23-zh-video-en-dubbing.md

## 背景

中文影片轉英文配音的兩個硬需求是**保留原講者音色(音色克隆)**與**鎖定專有名詞(熱詞)**。
阿里雲 Model Studio 的 Qwen LiveTranslate 有兩個模型,能力不同,需擇一。

## 方案比較

| | File mode `qwen3-livetranslate-flash` | Realtime `qwen3.5-livetranslate-flash-realtime` |
|---|---|---|
| 世代 | v3 | v3.5(較新) |
| 協定 | OpenAI 相容 HTTP(stream) | WebSocket |
| 音色克隆 | ❌ 僅預設音色 | ✅ `enable_voice_clone`/`voice_clone_options.frequency`/`voice` |
| 熱詞 | ❌ | ✅ `translation.corpus.phrases` |
| 整合複雜度 | 低(無狀態,易平行) | 較高(有狀態 session) |
| 平行吞吐 | 高 | 需多 session |

(已於 2026-06-23 查證官方文件。)

## 決策

採用 **`qwen3.5-livetranslate-flash-realtime`**。

## 理由

- 音色克隆與熱詞是專案硬需求,**僅 realtime 模型支援**;File mode 雖整合簡單、易平行,
  但缺這兩項即無法滿足需求。
- 「離線換品質」原假設不成立:品質領先且功能完整的是 realtime(v3.5),File mode 為較舊 v3。
- realtime 接受本地檔輸入,離線批次特性可由**我們的 CLI 編排層**(分段、循序、斷點)實現,
  不需要 File mode。

## 影響

- 引擎呼叫為 WebSocket session(方案 A:每段一 session)。
- 放棄 File mode 的「無狀態高平行」→ wall-clock 偏 ~1x,已接受(不並發保音色一致)。
- 衍生 Open Questions:session 時長上限、快於即時可行性、`frequency:always` 段間一致性、單價
  → 由 plan 的 WI-1 spike 驗證。
- 若 spike 顯示自我克隆不穩,fallback 為「同模型 + 註冊固定 voice id」,本決策不變。
