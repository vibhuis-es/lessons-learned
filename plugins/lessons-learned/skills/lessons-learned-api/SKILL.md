---
name: lessons-learned-api
description: Use when writing API endpoints, handling request validation, building API responses, or adding new routes. Contains production bugs and rules for the backend API layer.
---

# Lessons Learned — API (Backend)

> Example entries below are from a FastAPI app. Adapt to your framework.

## Quick Reference

| # | Rule |
|---|------|
| 1 | Coerce enriched / external data fields to scalars before including in API responses |

---

## Full Entries

### 1. Never return raw nested external fields in API responses

**Bug:** A `contact_info.phone` field came back as a dict `{English, Spanish, Fax}` instead of a string for some records. The frontend couldn't render it and crashed (React error #31: objects are not valid as React children).

**Rule:** Before including any field from enriched data, scraped data, or third-party sources in an API response, verify it is the expected scalar type. If it might be a dict or list, extract the relevant value explicitly.

```python
# ✅ Pattern: extract with fallback for any nested external field
def extract_scalar(value, fallback=""):
    if isinstance(value, dict):
        return next(iter(value.values()), fallback) or fallback
    if isinstance(value, list):
        return value[0] if value else fallback
    return value or fallback
```
