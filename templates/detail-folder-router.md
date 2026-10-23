---
title: "{{FOLDER}}"
type: router
status: active
created: {{MM-DD-YY}}
last_updated: {{MM-DD-YY}}
tags: [{{domain}}, router, meta]
owner: {{OWNER}}
maintainer: {{AGENT}}
---

# {{FOLDER}} — router

> [!summary] What this is
> The **detail layer** for {{topic}}: {{what lives here — spreadsheets, PDFs, raw exports, tools}}. Lives at `{{ABSOLUTE_PATH}}`, outside the vault, because {{binary / bulky / sync-hostile}} files don't belong in a synced vault. **The home vault holds only the spark-notes layer** — `{{HomeVault}}:Areas/{{Area}}/{{Pointer}}.md` — and that note is refreshed whenever the detail here changes.

## Read in this order

1. This file.
2. [`{{Sub1}}/{{Sub1}}.md`]({{Sub1}}/{{Sub1}}.md) — {{what the hub covers}}.
3. [`{{Sub2}}/{{Sub2}}.md`]({{Sub2}}/{{Sub2}}.md) — {{…}}.

## What's where

| Folder | Purpose | Hub |
|---|---|---|
| `{{Sub1}}/` | {{…}} | [`{{Sub1}}/{{Sub1}}.md`]({{Sub1}}/{{Sub1}}.md) |
| `{{Sub2}}/` | {{…}} | [`{{Sub2}}/{{Sub2}}.md`]({{Sub2}}/{{Sub2}}.md) |

## How this folder relates to the rest

- **{{HomeVault}}** → the hub + the one-screen pointer. Nothing operational lives there.
- **{{Other systems}}** → {{apps, repos, working vaults this folder feeds or reads}}.

## Conventions

- **Hub file pattern** (mirrors the vault): every subfolder has a `<Folder>.md` with a summary callout, a Contents list and Open threads. Add the hub when you add the folder.
- **Dates** `{{profile.identity.locale_date_format}}`; dated docs carry the date in the name.
- **Links** are relative markdown links, not wikilinks; this folder is not a vault.
- **Numbers** are allowed and expected — this is the detail layer. The pointer in the vault keeps them abstract.
- **Security:** no account numbers, credentials or login details in any file. Nothing here is committed to a repo or pasted into a vault inbox.
- **Agents:** inbox processors are deny-listed from this folder. Any agent working here reads the hubs first and bumps `last_updated` on what it touches.

## Open threads

- {{…}}
