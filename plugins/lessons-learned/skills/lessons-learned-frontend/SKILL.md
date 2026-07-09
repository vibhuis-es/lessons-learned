---
name: lessons-learned-frontend
description: Use when writing frontend components, rendering API data, handling client state, or building UI that displays data from the backend. Contains production bugs and rules for the frontend.
---

# Lessons Learned — Frontend

> Example entries below are from a React app. Adapt to your framework.

## Quick Reference

| # | Rule |
|---|------|
| 1 | Never render a field from API data directly — it may be an object, not a scalar |

---

## Full Entries

### 1. Coerce API fields to scalars before rendering

**Bug:** A `contact_info.phone` value was stored as `{English: "...", Spanish: "...", Fax: "..."}` for some records. The backend returned the raw object. React threw error #31 (objects are not valid as React children) when rendering `{record.phone}`.

**Rule:** Any field sourced from enriched data, external scraped data, or third-party APIs may be an object instead of a string. Never trust the type. Prefer coercing to a scalar in the backend before returning in the API response — don't push type-handling to the frontend.

```python
# ✅ Backend: safe extraction before returning in API response
raw = contact_info.get("phone") or ""
phone = (next(iter(raw.values()), "") if isinstance(raw, dict) else raw) or ""
```

If you must handle it in the frontend (e.g. the backend is shared / can't be changed):

```jsx
// ✅ Safe render — guard against object values
{typeof record.phone === 'string' ? record.phone : '-'}
```
