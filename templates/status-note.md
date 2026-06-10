---
title: "{{VAULT_NAME}} — Status {{MM-DD-YY}}"
type: note
created: {{MM-DD-YY-HHMM}}
from: {{VAULT_NAME}}
to: {{HOME_VAULT or self}}
archived: false
tags: [status, {{VAULT_NAME}}]
---

# {{VAULT_NAME}} — Status as of {{MM-DD-YY-HHMM}}

> [!info] Scraper output — a digest with pointers, NOT a copy of the reports
> The status producer fills this from the vault's recent activity. Keep it thin and link-rich: a few lines on what changed, each pointing at the source report/note. The home-station's daily brief digests this; it never re-derives the detail.

**What changed since last status:**
- {{e.g. Audit ran — clean. → [[Latest Audit]]}}
- {{e.g. Pruner cleared N stale files.}}
- {{e.g. Project X advanced to {{milestone}} — [[X — Hub]]}}

**Active / in motion:** {{the projects currently moving, one line each}}

**Flags for attention:** {{anything the reader should notice; "none" is a valid answer}}

---
_Recency note for the presenter: this status is current as of the timestamp above. If it's older than expected, the project may simply have been worked in the background — check the linked sources before assuming it's stale._
