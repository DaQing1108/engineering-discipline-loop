# engineering-discipline-loop

A Claude Code skill that turns a senior engineer's coding discipline into a workflow
an agent actually follows — every time, not just when it feels like it.

## The Problem

Left to their own judgment, coding agents tend to skip the boring-but-critical parts
of software engineering:

- **No read-before-write** — editing a file without first understanding what's around it
- **Over-large diffs** — one giant commit instead of small, reviewable steps
- **Claiming tests pass without running them** — or running the wrong subset
- **Silently giving up on failures** — retrying forever, or quietly abandoning the task
- **No cross-session continuity** — losing all context the moment a session ends,
  forcing a full re-explore on every resume

`engineering-discipline-loop` is a Markdown-based Skill for [Claude Code](https://docs.claude.com/claude-code)
that wraps a disciplined nine-step workflow (and a lightweight six-step variant for
small changes) around every coding task, with built-in state persistence, a
three-failure termination rule, and git-stash rollback.

There is no application code here, no build step, no dependencies to install.
This is pure Markdown that Claude Code reads and follows as instructions.

## What It Does

- **Full 9-step path** (new features, refactors, DB/schema changes, cross-module work):
  Explore → Plan (stop for approval) → CLAUDE.md conflict check → small-step changes
  (≤50 lines each) → hooks confirmation → write tests → independent review agent →
  requirement (AC) verification → re-test/re-review close-loop → `/ship`
- **Lite 6-step path** (bug fixes, config tweaks, copy fixes, small UI changes):
  Explore → Change → Quick Check → Test → Verify → Hooks quick check → Ship
- **Risk-based routing** — a built-in fallback risk assessment (L0–L4) forces small
  tasks up to the full path when the blast radius is bigger than it looks, and blocks
  L4 (irreversible / production) tasks outright pending manual review
- **`.loop-state-{task-id}.md`** — a per-task state file that lets an agent resume
  exactly where it left off in a later session, without re-exploring the codebase
- **3-failure termination rule** — the same step failing three times halts execution
  with `⛔ LOOP BLOCKED` and a summary of what was tried, instead of looping forever
- **git-stash rollback** — a failed `/ship` stashes the working tree and reports the
  stash reference instead of leaving a half-finished commit

## Install

Copy the folder into your personal skills directory so it's available in every project:

```bash
git clone https://github.com/DaQing1108/engineering-discipline-loop.git
mkdir -p ~/.claude/skills
cp -r engineering-discipline-loop ~/.claude/skills/engineering-discipline-loop
```

Or drop it into a single project instead, so it's scoped to that repo:

```bash
mkdir -p .claude/skills
cp -r engineering-discipline-loop .claude/skills/engineering-discipline-loop
```

Claude Code picks up skills under `~/.claude/skills/` (global) or `.claude/skills/`
(project-scoped) automatically — no restart or registration step needed beyond the copy.

### Hooks (optional)

`SKILL.md` describes four `PreToolUse` hook scripts (entry check, dependency
check, diff-size check, ship-gate check) that back a few of its rules with an
automated tool-layer check instead of relying on the agent alone. They ship in
[`hooks/`](hooks/) but aren't wired up by the copy above — see
[`hooks/README.md`](hooks/README.md) for what each one does and how to
register them in `settings.json`.

## Use

Inside a Claude Code session:

```
/engineering-discipline-loop Add rate limiting to the /api/upload endpoint
```

The skill also triggers implicitly on phrasing like "implement X", "modify Y module",
"continue yesterday's task", or when a `task-router`-style harness has already routed
an L0–L3 coding task to you. See `SKILL.md` for the full trigger list.

### Full path vs. lite path, in practice

```
/engineering-discipline-loop Fix typo on the login page
```
→ Small, single-module, no schema/architecture impact → **lite 6-step path**.
Explore (≤3 files) → Change (≤50 lines) → 5-question Quick Check → Test the
affected module → Verify diff is clean → Hooks quick check → Ship. No approval
stop in the middle — the whole thing can complete unattended if nothing fails.

```
/engineering-discipline-loop Add an audio pre-processing module to the STT pipeline
```
→ New feature, cross-module → **full 9-step path**. Step 1 (Explore) is read-only;
Step 2 (Plan) always stops and waits for you to reply "proceed" before any file is
touched; Step 7 spawns an independent review-agent pass instead of self-review;
Step 7.5 re-verifies every acceptance criterion from the approved Plan before
shipping.

Both paths refuse to run `/ship` without confirmed git hooks, and both persist
progress to a `.loop-state-*.md` file so a dropped session can resume from the
exact step it stopped at.

## Compared with mattpocock/skills

[mattpocock/skills](https://github.com/mattpocock/skills) is a separate, optional
plugin. The two solve different problems and work well together: this skill checks
that **every step of the process happened**, while Matt Pocock's skills teach **how
to do individual steps well**. (Compared against plugin v1.2.0.)

| | engineering-discipline-loop | mattpocock/skills |
|---|---|---|
| Form | One end-to-end workflow (9-step or 6-step) | 22 small skills, used one at a time |
| Main goal | Controlled, traceable, stoppable changes | Better requirements, design, tests, and debugging |
| Enforcement | Instructions, plus four optional hooks (two can block a tool call) | Instructions |
| Risk control | L0–L4 levels, path denylist, 3-failure stop | No shared risk levels |
| Resuming work | Automatic, from `.loop-state-*.md` | Manual, with `handoff` |
| Verification | Independent review, per-AC checks, sampled re-verification | `code-review` checks standards and spec in parallel |
| Invocation | Triggered by coding tasks | 9 can be invoked by the agent, 13 only by the user |
| Main cost | Fixed overhead, even on small tasks | You choose the right skill at the right time |

Which one to use:

| Situation | Use |
|---|---|
| The idea is still vague | `grill-with-docs` (user-invoked) |
| Comparing module designs or trying a prototype | `codebase-design`, `prototype` |
| Changing code | `engineering-discipline-loop` |
| Stuck on requirements, tests, or a bug during a loop | Stay in the loop and borrow the matching skill |

The loop already marks where it can borrow `grilling`, `tdd`, `code-review`, and
`diagnosing-bugs`. They never replace a loop step, and the loop works fully without
the plugin installed.

Avoid running two main workflows on the same task. For example, `implement` also goes
from coding through review to commit, so combining it with the loop duplicates the
review and can bypass the loop's acceptance checks.

## Reference Material

- [`references/eval-scenarios.md`](references/eval-scenarios.md) — the twenty-six
  manual eval scenarios (E01–E26) used to validate the skill's actual behavior
  before every version bump (there is no automated test runner for this — see
  [CONTRIBUTING.md](CONTRIBUTING.md))
- [`references/governance.md`](references/governance.md) — ownership, optional
  integrations, update triggers, and a structured known-limitations table
- [`references/init.md`](references/init.md) — the cold-start onboarding flow to run
  once before first use in a new project (`references/init.md` is what `SKILL.md`
  points to when you say "first time using discipline-loop in this project")
- [`references/output-templates.md`](references/output-templates.md) — output format
  templates for conditionally-triggered messages (environment mismatch, resume
  checkpoint listing, risk-assessment fallback, L4 block, loop termination, ship
  failure) — kept out of `SKILL.md` since they're read only when that specific
  condition fires, not on every task
- [`references/output-spec.md`](references/output-spec.md) — the full
  `.loop-state-*.md` schema, filename convention, lifecycle, and change boundaries
- [`references/quality-standards.md`](references/quality-standards.md) — the
  three-tier delivery quality bar and the pre-ship self-review checklist
- [`CHANGELOG.md`](CHANGELOG.md) — full version history, from v1.0.0 to the current release

## Using with Claude Code

This project *is* a Claude Code skill — using it with Claude Code is the whole point.
For working on this repository itself (not just using the skill it ships), see
[CLAUDE.md](CLAUDE.md).

## License

MIT — see [LICENSE](LICENSE)

## Governance

- Branch: `main`
- Changes should go through pull requests
- Repo validation is documented in [CONTRIBUTING.md](CONTRIBUTING.md) and enforced in
  [`.github/workflows/ci.yml`](.github/workflows/ci.yml)
- File ownership defaults to [`.github/CODEOWNERS`](.github/CODEOWNERS)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Current State
Last checkpoint: 2026-12-23 17:01
Phase: v1.21.1 → v1.21.3 引用修正、驗證者備援與健檢提醒
Working: main 為 v1.21.2，CI 通過；v1.21.3（指令名稱修正）在 PR #4，CI 通過、無合併衝突；10 項 hook 自動檢查全過，其餘 eval 場景以文字對照確認
Next action: 核准或合併 PR #4，再更新本機 main
Blockers: PR #4 需要審核核准才能合併

## Checkpoint History
### 2026-12-23 17:01｜v1.21.1 → v1.21.3 引用修正、驗證者備援與健檢提醒
- Completed: 修正 mattpocock-skills 引用並新增 Step 7.5 驗證者備援（v1.21.1）；健檢提醒改為只計上次確認後的事件（v1.21.2）；指令名稱更正為 `/engineering-discipline-loop`（v1.21.3，PR #4）；README 新增與 mattpocock/skills 的比較；CI 的 actions/checkout 升至 v7
- State: PR #1–#3 已合併，main CI 通過；PR #4 CI 通過，待審核；備援驗證實際執行過一次，之後補上的共通規則與健檢提醒尚未在真實任務中執行
- Next: 核准或合併 PR #4

### 2026-08-24 12:00｜v1.17.0 → v1.19.0 OSS 鏡像同步
- Completed: 同步 hooks/discipline-loop-entry-check.js（多子專案 meta-workspace 路徑判斷修復）；同步 SKILL.md/eval-scenarios.md/output-templates.md/governance.md/CHANGELOG.md 版本內容；補齊 README.md/CLAUDE.md/CONTRIBUTING.md 的 E01-E24→E01-E25 引用（含過程中額外發現的 2 處殘留）
- State: 25/25 eval 場景驗證通過，獨立 code-reviewer subagent 審查 0 CRITICAL/HIGH/MEDIUM，commit `0109aec` 已 push
- Next: 待新任務觸發
