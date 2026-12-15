---
name: run-tickets
description: "Drive a ticket set to completion unattended (observer/driver mode). Spawn one fresh background agent per ticket, verify each landing, and never write code in the main session — so a whole effort finishes without occupying your context. Use whenever the user asks to 无人值守/观察者模式/后台跑完/overnight-run a ticket set, to 'run all tickets', to keep implementing tickets without occupying the main session, or to resume a stalled unattended run — typically after tickets were broken down via /to-tickets. Not for interactive single-ticket work."
disable-model-invocation: true
---

# Run Tickets（无人值守驱动者模式）

Turn this session into a **driver**: orchestrate a ticket set to completion by spawning one fresh background agent per ticket, verifying each landing, and spawning the next. The driver is an **observer** — it never implements.

## Why this shape

Background agents work in their own context windows (a ticket can burn hundreds of thousands of tokens there); the driver only receives a short completion report. If the driver ever starts reading source or fixing code itself, its context balloons and the whole point is lost. The repo (tickets, status lines, commit history) is the durable state — any fresh session can resume from it.

## When to use this vs `implement-spec`

Use `run-tickets` when the ticket set is large, the main session must stay free, or the run should survive across sessions. Use `implement-spec` when you want parallel throughput inside one spec and are fine with the orchestrator occupying the main session. They compose: `run-tickets` can hand a single ticket to `implement-spec` internally (see "The loop"), but ticket-level serialization still applies.

## Inputs

1. **Ticket set**: a directory of ticket files (e.g. `.scratch/<slug>/issues/`) or an equivalent tracker query. If the user didn't name one, discover it: read `AGENTS.md` / `docs/agents/issue-tracker.md` for the repo's tracker convention; if several efforts exist, ask which slug.
2. Optional: per-session ticket budget (default: none — run until done or blocked), whether to set up a dead-man cron (see below; default: offer, don't auto-create).

## Startup self-check

1. Read repo conventions (`AGENTS.md`, tracker config) and the ticket set's `spec.md` if present.
2. Confirm the integration branch exists with a clean tree; run build + tests once — fix red before starting.
3. Scan ticket `Status:` lines; compute the **frontier** = open tickets whose `Blocked by` are all resolved, lowest number first.
4. If a ticket is `ready-for-agent` but its Comments record an unresolved blocker, skip it per stop rule R1.
5. **Ticket quality gate**: a ticket is spawn-eligible only if it has testable acceptance criteria, a non-empty `## Out of scope` section, a `## Rejected alternatives` section (may be "none"), and complete `Blocked by`. A ticket missing any of these is marked `needs-triage`, excluded from the frontier, and listed in the final report.

## The loop (one ticket at a time)

**Serial at the ticket level (ticket-granular), not the agent level.** Exactly one ticket is in flight at a time. But if a single ticket goes through `implement-spec`, that skill's hard cap of 3 implementer subagents still applies inside the ticket.

**Spawn**: launch a background agent (`run_in_background`) with this prompt template. Fill the bracketed parts; keep the inline discipline verbatim (see `FORK.md` for the sync obligation).

```
你是 <项目名> 的实现工程师，完成一张工单：<NN> <标题>。

必读（按序读完再动手）：
1. AGENTS.md（分支规范与编码规范——硬约束）
2. <工单文件路径>（含 ## Out of scope 与 ## Rejected alternatives，务必读完再动手）
3. <规格出处：工单内的 spec 路径 + 段落号，逐条列出>
4. CONTEXT.md（若仓库有）

纪律（内联，不可跳过）：
- 默认直接实现，用既有测试验证；仅当工单要求 TDD 或触及高风险类目
  （协议编解码 / 加密认证 / 路由决策 / 并发状态机 / 配置迁移）才走
  红-绿-重构。
- 若改动 seam 无测试覆盖，补一个针对该 seam 的最小回归测试（不要求红-绿，
  但必须随改动提交）；成本明显不成比例时，在工单标记 no-regression-hook
  并说明理由。
- 收尾跑一次全量测试；按 code-review 双轴（编码规范＋规格符合）自审后提交。

流程：
0. 确认在集成分支且工作树干净；核对 Blocked by 均 resolved，否则报告退出。
1. 实现本票，提交到当前分支。
2. 工单置 Status: claimed（提交）；git checkout -b feat/<slug> <集成分支>。
3. 落地：切回集成分支 --ff-only 合并、删分支。
4. 工单置 resolved、勾选验收标准、Comments 追加验收证据（测试名/输出摘要）。
5. 最终报告：票号与状态、最新提交、测试摘要、改动文件列表、遗留/待人工项。

停止与跳过：规格缺口/需基线外依赖/两次尝试失败 → 置回 ready-for-agent＋
Comments 记卡点＋报告说明；真机/提权/真网类验收完成可自动化部分并标注
"待人工"；严禁半成品落地、擅改规格文档、同时多条任务分支。
```

**Verify** (light commands only): ticket resolved + landing commit exists + build green. If the agent parked the ticket per stop rules, record the blocker and move on.

**Scope check**: the completion report lists changed files. Compare against the ticket's `## Out of scope`. If the agent touched files outside the ticket's declared surface, mark the ticket `needs-review` (do **not** reject the landing), note the out-of-scope files, and continue with the next ticket. You are reading a file list, not a diff.

**If verification fails** (ticket not resolved, landing commit missing, build red): do **not** trust the report. Set the ticket back to `ready-for-agent`, append `Comments: landing verification failed: <具体原因>`, and respawn once. A second failure falls under R5. Verify runs **build + the ticket's own tests**, not the full suite.

**Repeat**: recompute the frontier, spawn the next agent. Never spawn two tickets at once unless the user explicitly asked for parallelism.

## Stop rules (decide for the absent user)

- R1 Spec gap / ticket conflict: record in Comments, set back to `ready-for-agent`, skip; if the frontier is fully blocked, stop and report.
- R2 Red tests: fix within the ticket's scope. Upstream defects: do **not** fix inside the current ticket. Record a new ticket or a note, and proceed. Only fix directly when explicitly authorised.
- R3 Dependency outside the repo's approved baseline: treat as R1.
- R4 Acceptance needing real hardware / elevation / live network: complete what is automatable, check the box with a「待人工」note; never block on it.
- R5 Two failed attempts on one ticket: park it (R1 mechanics).
- R6 Never: land half-done work, skip a closure step, edit spec/ADR/convention docs, or run parallel task branches.

## Final report

When everything is resolved (or parked): run full build + tests once, then report — per-ticket status table, consolidated manual-verification checklist, skipped tickets with reasons, `needs-review` tickets with out-of-scope files, and a release recommendation.

Write `run-report.md` into the ticket set directory: per ticket, wall-clock duration, respawn count, whether a stop rule fired. Keep these out of the driver's context.

## Context budget & handoff

The driver stays lean by design. If the session does grow long: finish the current ticket, land it, then hand off — the one-line resume prompt is "按 <工单集> 的驱动者纪律继续".

## Dead-man cron (optional)

If the user wants survival across session death, offer a recurring scheduled task (1–2h interval): run the anti-collision self-check first — **any active background agent, a dirty tree, an existing `feat/*` branch, or a commit within 30 minutes → exit silently**. If the harness cannot query active agents, degrade to "any `feat/*` branch exists → exit silently": a missed run is cheap, a double-spawn is not. Otherwise resume with a per-session budget of ~3 tickets. Always remind the user to delete it in the final report — and delete it yourself if asked.
