# Lessons Learned — a self-maintaining skill framework for Claude Code

Stop shipping the same production bug twice.

**Lessons Learned** is a [Claude Code plugin](https://code.claude.com/docs/en/plugins) built as a
**router skill + domain sub-skills**. Whenever Claude is about to write code, the top-level
`lessons-learned` skill activates and routes to the relevant sub-skill for that area — `db`, `api`,
`frontend`, `jobs`, or `email` — surfacing your team's hard-won rules *before* a single line is
written. No config and no code: the routing is driven entirely by each skill's `description`
frontmatter.

---

## The problem it solves

Every team hits the same painful bug twice: someone fixes a subtle production issue, six weeks later
a different person (or the same person) writes the exact code that reintroduces it. The fix lived in
a PR description, a Slack thread, someone's memory — not anywhere the next author would look.

This plugin turns each incident into a durable rule that Claude reads *at the moment it matters* —
while writing code in that area — so the knowledge is applied, not archived.

---

## How it works

Each skill is a folder containing a single `SKILL.md`. The YAML frontmatter is the whole mechanism:

```yaml
---
name: lessons-learned-db
description: Use when writing database queries, accessing collections/tables, converting IDs, or paginating data. Contains production bugs and rules for the data layer.
---
```

Claude reads those `description` lines and **invokes the matching skill on its own**. There is no
dispatcher code — the model matches your task to the skill whose description fits.

The top-level `lessons-learned` skill is the **router**. Its description (`"Use when writing any new
code…"`) makes it fire broadly; its body is an index table that points Claude at the one sub-skill
that matches the task, so only the relevant lessons load into context — never all of them at once.

```
                    ┌─────────────────────────────┐
   "writing code" → │  lessons-learned  (router)  │
                    └──────────────┬──────────────┘
                                   │  matches task area, loads ONE:
      ┌───────────────┬───────────┼───────────┬───────────────┐
      ▼               ▼           ▼           ▼               ▼
 lessons-       lessons-     lessons-     lessons-        lessons-
 learned-db    learned-api  learned-     learned-jobs    learned-email
                            frontend
 queries,      endpoints,   rendering    background/     sending,
 IDs,          validation,  API data,    scheduled       bounces,
 pagination    responses    client state tasks           campaigns
```

**Why route instead of one big skill?** Context economy and precision. A single mega-skill would dump
every rule into every task. Routing keeps each invocation focused on the ~4 rules that actually apply,
and the structure scales — add `lessons-learned-auth`, `lessons-learned-scraping`, etc. as new domains
emerge.

---

## Install

```shell
/plugin marketplace add vibhu-bhutani/lessons-learned   # replace with the repo's owner/name
/plugin install lessons-learned@vibhu-plugins
```

- The first argument is the **GitHub `owner/repo`** hosting this marketplace.
- `lessons-learned` is the **plugin** name; `vibhu-plugins` is the **marketplace** name (the `name`
  field in `.claude-plugin/marketplace.json`).

Prefer not to use the plugin system? Copy any skill folder from
`plugins/lessons-learned/skills/` into your own `~/.claude/skills/` (personal) or your project's
`.claude/skills/` (shared with the repo). Each folder is a self-contained skill.

### Auto-install for a whole team

Commit this to your project's `.claude/settings.json` so teammates get it automatically when they
trust the folder — no manual `/plugin marketplace add`:

```json
{
  "extraKnownMarketplaces": {
    "vibhu-plugins": {
      "source": { "source": "github", "repo": "vibhu-bhutani/lessons-learned" }
    }
  },
  "enabledPlugins": {
    "lessons-learned@vibhu-plugins": true
  }
}
```

---

## Make it yours

The example entries ship from a real Python/MongoDB + React app, with database and collection names
generalized. **They are illustrative — replace them with your own team's incidents.** The value isn't
the specific bugs; it's:

1. The **self-routing structure** (router → sub-skill by task area).
2. The **discipline** of recording each production bug as a `Bug:` / `Rule:` pair so it can't recur.

### Add a lesson

Append to the matching sub-skill's `SKILL.md`:

```
### N. Short title

**Bug:** What broke in production and where.
**Rule:** What to do instead.
[code example only if the rule isn't obvious from the text]
```

Then bump `version` in `plugins/lessons-learned/.claude-plugin/plugin.json` so installed copies pick
up the change.

### Add a new domain

1. Create `plugins/lessons-learned/skills/lessons-learned-<domain>/SKILL.md` with a clear
   `description:` (this is what makes Claude route to it).
2. Add a row to the router table in `skills/lessons-learned/SKILL.md`.

### Maintenance rules

- **Merge** entries that share a root cause.
- **Split** a sub-skill once it passes ~12 entries.
- Keep every `description` task-focused — it's the routing signal, so vague descriptions route poorly.

---

## Repository layout

```
.
├── .claude-plugin/
│   └── marketplace.json          # marketplace manifest (name: vibhu-plugins)
└── plugins/
    └── lessons-learned/
        ├── .claude-plugin/
        │   └── plugin.json       # plugin manifest (name, version, description)
        └── skills/
            ├── lessons-learned/          # router / index
            ├── lessons-learned-db/
            ├── lessons-learned-api/
            ├── lessons-learned-frontend/
            ├── lessons-learned-jobs/
            └── lessons-learned-email/
```

Validate any changes locally with:

```shell
claude plugin validate .
```

---

## License

MIT — see [LICENSE](LICENSE).
