---
name: lessons-learned-jobs
description: Use when writing background jobs, queue processors, or any scheduled/async task. Contains production bugs and rules for background processing.
---

# Lessons Learned — Background Jobs

## Quick Reference

| # | Rule |
|---|------|
| 1 | Track consecutive errors per unit of work — pause after N failures, don't loop forever |
| 2 | DB queries in jobs carry the same stale-connection risk — apply the retry + projection rules |

---

## Full Entries

### 1. Track consecutive errors per unit of work, pause after threshold

**Bug:** A recurring job looped over failing work items on every run, accumulating errors and creating noise. With no circuit-breaker, a single broken item would fail on every job execution indefinitely.

**Rule:** Track `consecutive_errors` on each work item. After 3 consecutive failures, mark it paused and stop attempting it. Log clearly so it's visible.

---

### 2. Apply DB rules to job queries too

**Bug:** The same stale-connection issues that affect API endpoints also affect background jobs — jobs query the same databases, so the same failure modes apply.

**Rule:** Background jobs that query the database follow the same rules as API endpoints:
- Project fields on large collections (see `lessons-learned-db` rule #1)
- Retry loop on rarely-queried databases (see `lessons-learned-db` rule #3)
- Wrap ID conversion per item (see `lessons-learned-db` rule #4)
