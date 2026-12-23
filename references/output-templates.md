# 輸出格式模板

> 由 `SKILL.md` 引用。以下都是條件觸發才需要輸出的格式模板（環境不符、斷點續跑、風險評估
> fallback、L4 阻斷、三次終止、ship 失敗），本身不是判斷邏輯——判斷「要不要」輸出這些訊息
> 的邏輯仍在 `SKILL.md` 對應的 Step 裡，這裡只放「輸出什麼」的格式。

## 0-0：環境不符警告（Chat / Cowork 環境時輸出）

```
⚠️ 環境不符：discipline-loop 需要在 Claude Code 執行

你目前在 [Chat / Cowork] 環境，無法執行以下操作：
  - 讀寫 .loop-state.md
  - 執行 git 指令與 hooks
  - 呼叫 /ship

建議行動：
  1. 切換到 Claude Code
  2. 貼上原始指令：/engineering-discipline-loop [你的任務描述]

如果只需要任務規劃（不執行），輸入「僅規劃」繼續。
```

收到「僅規劃」→ 執行 Step 1 EXPLORE + Step 2 PLAN，輸出完整 Plan 後停止，不繼續 Step 3 以後。

## 0-0：健檢門檻提醒（v1.21.0 新增，門檻超標時輸出，不暫停）

```
💡 健檢門檻已超標：hook-trigger-log.log 自上次確認後累積 [N] 筆（門檻 20）／距上次確認 [N] 週（門檻 6 週）
建議執行一次 governance.md 健檢（參考前三輪紀錄格式），非必須，不影響本次任務繼續。
```

只在實際超標的那一項填入數字，未超標的一項留空或省略該半句；不分析、不產出健檢結論，純提醒。

## 0-A：斷點續跑清單（發現未完成任務時輸出）

```
📂 發現未完成的任務

[若有多個，逐一列出]
#1  task-id: [task-id]
    任務：[task]
    開始時間：[started_at]
    風險等級：[risk_level] / 路徑：[path]
    目前進度：Step [current_step]
    已完成 Steps：[completed_steps 列表，每條一句摘要]

#2  task-id: [task-id]
    ...

選擇：
  A) 繼續 #[N] 的斷點（從 Step [current_step] 接續）
  B) 開始新任務（現有 state 檔保留，不刪除）

請回覆 A 或 B（若選 A 請指定編號，例如：A1）。
```

收到 **A（或 A1/A2...）** → 載入對應 `.loop-state-{task-id}.md`，從 `current_step` 接續，跳過 0-B / 0-C / 0-D
收到 **B** → 繼續 0-B，建立新的 state 檔（不刪除現有檔案）

## 0-C：內建風險評估 fallback（harness-rules 未安裝時使用）

```
內建風險評估（harness-rules 未安裝時使用）
────────────────────────────────────────
L0：文字修正、config 微調，無邏輯異動
L1：Bug fix、UI 調整，改動單一模組且無 DB 操作
L2：新功能、重構、跨模組改動
L3：架構調整、DB schema 變更、跨服務異動
L4：生產資料遷移、不可回滾的基礎設施變更

判斷標準：依任務描述自行評估，有疑慮一律升級，不降級。
```

**⚠️ fallback 時輸出：**
```
⚠️ harness-rules 未安裝，使用內建風險評估（fallback mode）。
判定風險等級：[L0–L3]
建議安裝 harness-rules Skill 以獲得更精確的評估。
```

## 0-C：L4 阻斷輸出格式

```
🚫 L4 BLOCKED — 任務風險等級超出自動執行範圍

任務：[任務描述]
風險判定：L4（[判定原因]）

L4 任務需要人工完整審核後才能執行，包含：
  • 確認回滾計畫已準備就緒
  • 確認受影響的下游系統已通知
  • 確認執行時間窗口（避免尖峰時段）

請在確認上述事項後，以明確指令重新啟動任務，或改用 CI/CD pipeline 執行。
```

## Step 3：新增依賴確認（manifest 偵測到新增 top-level 套件時輸出）

```
📦 偵測到新增依賴：[套件名稱]（來源：[manifest 檔案]）

理由：[為什麼需要這個依賴]
是否有更輕量的替代方案：[有/無，說明]

請確認後回覆「proceed」繼續，或提出其他方案。
```

收到「proceed」→ 繼續 Step 4。未確認前不得繼續。既有套件僅版本號變化不觸發此格式。

## Denylist 阻擋（Step 4／L-STEP 2 改動目標命中 path denylist 時輸出，v1.16.0 新增）

```
🚫 DENYLIST — 改動目標命中保護路徑
檔案：[路徑]
命中規則：[①/②/③ + 一句說明]

此類檔案涉及機密或安全邊界，不自動修改。
選擇：
  A) 確認修改（請說明理由，理由將記入 state 檔）
  B) 跳過此檔案，調整 Plan
請回覆 A 或 B。
```

收到明確回覆前，NEVER 改動該檔案；回覆 A 時將理由記入 `.loop-state` 對應 step 的 summary。

## ESCALATE_HUMAN（Step 7 Review Agent 因環境限制無法驗證時輸出，v1.16.0 新增）

```
⚠️ ESCALATE_HUMAN — Review 無法在此環境完成驗證
無法驗證的項目：
  - [項目：原因]
需人工驗證方式：
  - [具體步驟或指令]

State 檔保留於 Step 7，等待你的驗證結果或指示後繼續。
```

不視為失敗、不計入三次終止條件；收到使用者驗證結果或指示前，不自動繼續 Step 8。

## 三次終止：⛔ LOOP BLOCKED（同一 Step 失敗達三次時輸出）

```
⛔ LOOP BLOCKED
Step [N] 失敗 3 次，已停止執行。

嘗試記錄：
  第 1 次：[失敗原因與嘗試的解法]
  第 2 次：[失敗原因與嘗試的解法]
  第 3 次：[失敗原因與嘗試的解法]

根因判斷：[我認為問題根源在哪]
建議行動：[人工介入的建議方向]

等待指示，不自動繼續。
```

## Log 寫入格式（v1.14.0 新增，純追加，不分析）

`references/step7-verification-log.log`（Step 7.5 每條 AC 判定完成後追加；v1.18.0 新增風險等級
欄位，取自 `.loop-state.md` 的 `risk_level`，供健檢按任務複雜度分層量測 FAIL／rework 率，
判斷模型能力邊界，見 `references/governance.md` 第二輪健檢紀錄；v1.20.0 新增第 6 欄獨立驗證
結果，命中 Step 7.5 抽樣規則時記 `AGREE`／`DISAGREE`，未命中記 `NOT_SAMPLED`，見第三輪健檢
紀錄）：
```
2026-07-03 14:20 | 20260703-6e4a | L1 | AC-9 | PASS | NOT_SAMPLED
2026-07-03 14:20 | 20260703-6e4a | L1 | AC-10 | PASS(需用戶驗證) | NOT_SAMPLED
2026-08-24 09:12 | 20260824-p3k1 | L3 | AC-2 | FAIL | DISAGREE
```
v1.18.0 之前寫入的舊格式紀錄（無風險等級欄位）、v1.20.0 之前寫入的紀錄（無獨立驗證結果欄位）
均維持原樣不回填，健檢分析時以欄位數判斷可否納入對應分層統計。

`references/hook-trigger-log.log`（依賴偵測 hook block／needs_confirmation、行數警示 hook 觸發、
denylist 文字規則命中時追加；denylist_hit 由 agent 依 Step 4 規則寫入，非 hook 產生）：
```
2026-07-03 14:05 | dependency_block | package.json：新增套件 axios
2026-07-03 14:07 | needs_confirmation | pyproject.toml：偵測到可能的依賴變更，無法可靠解析
2026-07-03 14:10 | line_warning | SKILL.md：本次改動 62 行
2026-07-07 11:00 | denylist_hit | .env.production：命中規則①，等待 A/B 回覆
```

兩份 log 皆比照 `trigger-counts.log` 慣例：本機專用、非 git 管理、無需額外 `.gitignore` 處理，
寫入邏輯不得包含任何分析、統計、評分。

## Rollback：🛑 SHIP FAILED（`/ship` 失敗時輸出）

執行：
```bash
git stash
```

輸出：
```
🛑 SHIP FAILED
原因：[具體錯誤訊息]
已執行：git stash（stash 編號：stash@{N}）
Working tree 已回到乾淨狀態。
.loop-state.md 保留，下次 session 可繼續。
```
