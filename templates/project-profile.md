---
title: "{{PROJECT_NAME}} — Profile"
type: project-profile
project: "{{PROJECT_NAME}}"      # ── the six scraped keys (v1.6): the index generator reads exactly these ──
area: "{{bucket / domain}}"
contributors: [{{Owner}}]         # append-only — never remove a name
status: active                    # active | paused | sunset
stage: "{{phase or milestone}}"
updated: {{MM-DD-YY}}             # bump on every edit
created: {{MM-DD-YY}}
tier: T1            # T0 | T1 | T2  (see README methodology tiers)
archived: false
tags: [project, {{domain}}]
---

# {{PROJECT_NAME}}

> [!info] The anchor
> One paragraph: **what** this is, **why** it exists, and what's **in / out of scope**. If someone reads only this, they understand the project.

**What:** {{one-sentence description}}
**Why:** {{the reason it exists / the problem it solves}}
**Scope:** in — {{...}} · out — {{...}}
**Owner / vault:** {{who drives it; which vault holds the full workspace}}

## Status
{{latest one-line status — what's the current state and the next action}}

## Gates
- [ ] {{what the owner is waiting on — close by checking with a date: `- [x] … (MM-DD-YY)`, never by deleting}}

## Links
- Decision log: [[{{PROJECT_NAME}} — Decisions]]
- Hub: [[{{PROJECT_NAME}} — Hub]]
- (if work lives in another vault) Full workspace: `{{OtherVault}}:Projects/{{PROJECT_NAME}}/`
