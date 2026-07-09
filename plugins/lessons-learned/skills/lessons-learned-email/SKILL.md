---
name: lessons-learned-email
description: Use when writing email sending logic, campaign delivery, transactional email integration, bounce handling, or magic link generation. Contains production bugs and rules for email functionality.
---

# Lessons Learned — Email & Campaigns

> This sub-skill is intentionally sparse — it's a template for the domain. Fill it with your own
> incidents. It also demonstrates how to seed a new sub-skill before bugs accumulate.

## Quick Reference

| # | Rule |
|---|------|
| 1 | Always check for a prior hard bounce before resending to a recipient |
| 2 | Link/token generation and email sending are separate steps — never assume both succeeded |

---

## Full Entries

*Entries will be added as production bugs are found and fixed.*

---

> **Note:** Add entries here when email/campaign bugs are found in production, using the format:
> ```
> ### N. Short title
> **Bug:** What broke.
> **Rule:** What to do instead.
> ```
