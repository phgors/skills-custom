# FORK

Baseline: `mattpocock/skills@v1.3.2`
Synced via: `git rebase upstream/<new-tag>`，冲突按「策略段落优先、正文修复照收」解决。

## Local policy commits

| Commit | File | Intent |
|---|---|---|
| `policy(tdd)` | `skills/engineering/tdd/SKILL.md` | TDD opt-in with risk gate |
| `policy(implement)` | `skills/engineering/implement/SKILL.md` | Regression hook on direct path |
| `policy(grilling)` | `skills/productivity/grilling/SKILL.md` | Operationalized stop conditions |
| `policy(implement-spec)` | `skills/engineering/implement-spec/SKILL.md` | Cap concurrency at 3 |
| `policy(ask-matt)` | `skills/engineering/ask-matt/PHASE-BOUNDARIES.md` | Clarify phase boundary for implement |
| `docs(glossary)` | `GLOSSARY.md` | Project terms |
| `feat(to-tickets)` | `skills/engineering/to-tickets/SKILL.md` | Require Out of scope / Rejected alternatives |
| `feat(run-tickets)` | `skills/engineering/run-tickets/SKILL.md` | Local addition |

## Local additions (not upstream)

| File | Depends on | Sync trigger | Check |
|---|---|---|---|
| `skills/engineering/run-tickets/SKILL.md` | `skills/engineering/implement/SKILL.md`（默认直建 + 回归钩子） | 改 implement 这两段时 | `grep no-regression-hook` 双命中 |
| `skills/engineering/run-tickets/SKILL.md` | `skills/engineering/tdd/SKILL.md`（高风险类目） | 改 tdd description 类目时 | 类目逐项比对 |
| `skills/engineering/run-tickets/SKILL.md` | `skills/engineering/to-tickets/SKILL.md`（Out of scope / Rejected alternatives） | 改 to-tickets 输出模板时 | 模板含这两节 |
| `skills/engineering/run-tickets/SKILL.md` | `GLOSSARY.md`（Driver / Frontier / Landing verification） | 改对应条目时 | 措辞一致 |

## Sync commands

```bash
git fetch upstream --tags
git rebase upstream/<new-tag>
node scripts/check-frontmatter.mjs
git push --force-with-lease
```

> 基线 v1.3.2 尚未包含 `scripts/check-frontmatter.mjs`；该命令在上游脚本出现后生效，在此之前可跳过。
