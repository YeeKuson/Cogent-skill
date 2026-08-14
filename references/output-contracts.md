# Output Contracts

Use the smallest output that fits the route.

## Repository orientation

```markdown
## 一句话概述
<system purpose in plain language>

## 关键路径
<entry → validation → core logic → state/external system → output>

## 与当前任务相关的文件
- path: role and why it matters

## 已确认约束
- invariant + evidence

## 未确认与风险
- inference, impact, and next verification
```

## Change proposal

```markdown
Goal:
Current behavior/evidence:
Proposed file and boundary changes:
Non-goals:
Risk and impact:
Verification:
Rollback:
Decision required:
```

## Delivery report

```markdown
Outcome:
Changed:
Verified with:
Observed result:
Remaining risk or NOT_RUN:
```

## Determinism finding

```markdown
ID:
Evidence:
Ambiguity:
Impact on current task:
Smallest durable constraint:
Verification:
```

Do not output a score without the evidence ledger from [determinism-audit.md](determinism-audit.md). Do not present inferred architecture as fact.
