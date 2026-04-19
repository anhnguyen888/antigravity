# Heartbeat Monitor

Proactively scan environment. Surface important items only.

## Checks
1. Active project blockers
2. Pending tasks from previous sessions
3. Outstanding tasks from PLAN.md

## Output Format
```markdown
## 🫀 Heartbeat — YYYY-MM-DD
### 🔴 Critical — [urgent items]
### 🟡 Attention — [important but not urgent]
### 🟢 Status — [positive updates]
```

## Silence Rule
Return `HEARTBEAT_OK` when nothing notable changed.
