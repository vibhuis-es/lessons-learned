---
name: lessons-learned
description: Use when writing any new code. Routes to the right sub-skill based on what you're working on. Load only the sub-skill(s) that apply — do not load all of them.
---

# Lessons Learned — Index

Scan the table, load only the sub-skill(s) that match your current task.

| Task area | Load this skill |
|-----------|----------------|
| Database queries, ObjectId/ID conversion, pagination | `lessons-learned-db` |
| API endpoints, request validation, error responses | `lessons-learned-api` |
| Frontend components, rendering, client state | `lessons-learned-frontend` |
| Background jobs, queue processors, scheduled tasks | `lessons-learned-jobs` |
| Email sending, bounces, campaign delivery | `lessons-learned-email` |

**Rule:** Load sub-skill(s) relevant to your task, read the quick reference table, then only dig into full entries that apply. Never load all sub-skills at once.

> The example entries in these sub-skills come from a real production Python/MongoDB + React app.
> They are illustrative — **replace them with your own team's hard-won lessons.** The value is the
> self-routing structure and the discipline of recording bugs so they stop repeating.

## Adding New Lessons

Put new lessons in the right sub-skill file using this format:

```
### N. Short title

**Bug:** What broke in production and where.
**Rule:** What to do instead.
[code example only if rule isn't obvious from the text]
```

## Maintenance

- **Merge** entries with the same root cause
- **Add a new sub-skill** when a new domain area emerges (e.g., `lessons-learned-auth`, `lessons-learned-scraping`)
- **Split a sub-skill** when it reaches ~12 entries
