---
title: Engine Surface — folders, metadata contract, pipelines, naming
type: reference
created: 06-09-26
tags: [om-system-export, skeleton, engine]
---

# Engine Surface

The agnostic machinery. Everything here is the same in every vault; values that would differ are shown as `profile.*` tokens.

## 1. Folder skeleton

Leading-underscore folders sort to the top of the file explorer and hold pipeline plumbing; the rest are content homes.

```
<profile.paths.vault_root>/
  Home.md               # vault MOC / landing note (permanent; exempt from dated naming)
  Memory.md             # always-read ROUTER — at vault ROOT (the cold-start beacon); read fully first
  Build Record.md       # provenance: which skeleton version built/updated this vault (from templates/)
  profile.yaml          # the filled instance — referenced by PATH, not a wikilink
  Memory/               # the router's sub-files (Memory.md points in here)
    Profile.md          # durable facts about the user
    Setup.md            # technical environment + conventions
    Active.md           # the FLEET LEDGER — in-flight threads across the fleet (volatile; pruned on a cycle;
                        #   read by the brief and the pruner, NEVER at agent boot — v1.6)
    Bulletins.md        # true cross-cohort notices only — audience + date + remove-by; ~2k cap; read at boot (v1.6)
  _Inbox/               # root = auto-consumed scheduler lane
    <agent>/            # per-agent manual lanes (cohort vaults) + _Archive/
  _Daily Brief_/        # ROOT-LEVEL home for daily briefs (human- + dashboard-facing)
    <YYYY>/<MM Month>/  #   format is `06 June` (zero-padded number + space + month name,
                        #   so it sorts chronologically AND reads cleanly). e.g. 2026/06 June/
  _Outputs/             # default output home + _Done/ (archive)
  Generated/
    Reports/  Briefings/  Drafts/      # each with an Archive/ subfolder
  _Reference_/          # per-machine snapshots (cohort vaults) + _Archive/
    <machine>/{schedulers,agents,skills}
  _Status/              # status notes — self (`_Status/<vault>.md`) + pushed-in fleet statuses (home)
  Areas/                # CONTENT — Projects/ + emergent domain folders
```

A single-machine `standalone` vault can drop `_Inbox/<agent>/`, `_Reference_/`, and `_Status/`.

> **Cold-start beacon — keep `Memory.md` at the vault root.** Nothing in Cowork auto-reads a file *because* it's named `Memory.md` — there's no built-in for that, and no `CLAUDE.md` is required. The "read it first" behavior is **convention**: the orientation/pre-flight ritual reads it, and the file's own header declares itself the entry point. Root placement is what makes it **discoverable** — the beacon a fresh agent (or the pre-flight) finds at the top of the vault. Nesting it inside `Memory/` doesn't break readability, but it breaks that convention and anything that expects the router at root. The `Memory/` folder holds only the sub-files the router points into.

## 2. Metadata contract (the most agnostic layer)

- **Frontmatter on every generated file.** Minimum: `title`, `type`, `created` (or `date`), `tags`, and `archived: false`.
- **`type` vocabulary** — start from `profile.conventions.type_vocabulary_core`: `report, briefing, draft, reference, how-to, note, project-profile, memory, index, identity-record`. Add domain-specific types only as a domain matures.
- **Naming pattern** — `profile.conventions.naming_pattern`, default `<Title>--<MM-DD-YY[-HHMM]>[--<Author>]`. The date format inside is `profile.identity.locale_date_format`.
- **Permanent-note exemption:** stable, hand-maintained notes are **exempt from the dated naming pattern** (they keep fixed names and are updated in place, not re-created): `Memory.md` and its siblings, `Home.md`/MOCs, project hubs, and per-vault `_Status/<vault>.md`. The dated pattern applies to generated/dated artifacts (reports, briefings, drafts, inbox items).
- **Output routing by `type`/`output`** — `report → Generated/Reports/`, generic `briefing → Generated/Briefings/`, `draft → Generated/Drafts/`, unknown → `_Outputs/`.
- **The daily brief is the exception — it does NOT go under `Generated/`.** It's the primary human-facing daily artifact and the dashboard consumes it, so it lands in a **root-level `_Daily Brief_/<YYYY>/<MM Month>/`** folder (leading underscore → sorts to top, trivially found). Reserve `Generated/Briefings/` for other, non-daily briefings.
- **Callout + link rules:** a blank line breaks a callout (keep callout bodies contiguous); only write `[[wikilinks]]` to targets confirmed to exist this session — otherwise plain text.

## 3. The archive lifecycle

Every file in an output lane carries `archived: false`. To retire it, set `archived: true`; a daily sweep moves `archived: true` files into the sibling `_Archive`/`_Done` folder and rewrites links. (The old "checkbox to archive" convention is deprecated — do not use it.)

## 4. The four pipelines

1. **Inbox** — drop → process → output → `_Done`. Root `_Inbox/` is auto-consumed by the processor; `_Inbox/<agent>/` lanes are manual and deliberately *not* auto-consumed. Processing an item flips it to `archived: true`. (With **no scheduler/processor installed**, root `_Inbox/` simply degrades to a manual intake lane — still drop → process → `_Done`, just run by hand.)
2. **Memory** — durable facts → `Profile`/`Setup`; in-flight → `Active` (the fleet ledger); true cross-cohort notices → `Bulletins`. Append, don't restructure. **Boot is lane-scoped:** an agent orients from the router, its own lane and namespace, and `Bulletins` — never from the ledger, which the brief and the pruner read. **Shared-memory rules:** third person on shared surfaces; what you read there is shared fact, not your own observation; judgment tasks answer blind-first. **Char caps** keep the ledger readable (entry ≤ ~1,500 · in-motion section ≤ ~15,000 · file ≤ ~30,000); the pruner compacts and routes decisions to the owning agent's lane as a flags note, and never rewrites a memory file in full (append / exact-string replace only — whole-file rewrites truncate).
3. **Scheduler** — recurring jobs (brief, status, hygiene, backup, security scan) in **two tiers**: **cloud tasks** (one account-wide list, lane-prefixed names, fresh session per run, device-bound) and **local tasks** (per-machine desktop entries invisible to other sessions). Cadences and lane prefixes live in the profile, not the engine. (Details in CROSS-MACHINE-AND-REPORTING §2.)
4. **Archive** — the daily sweep described in §3, also responsible for the per-agent inbox `_Archive` lanes.

## 4b. Skills (where an agent's procedures live)

Cloud sessions load only the **account skills** saved under the owner's account; vault-local `.claude/skills/` folders are the **canonical source copies** (file-over-app) and what native-shell agents (and a local coding CLI) read directly. An agent changes a skill by proposing the complete file; the owner saves it. Never store the master copy in a consumption location.

## 5. Navigation

- **Hub-note** pattern per area + a **Home MOC** landing (templates provided).
- **Native-only views**: use Obsidian **Bases** (`.base`) for database-like views. Do **not** make community plugins (Dataview, etc.) load-bearing — the engine assumes a stock Obsidian install.

## 6. What's a token vs what's fixed

Fixed (engine): folder *shapes*, the metadata *contract*, the four *pipeline* behaviors, the naming *pattern*, the archive *lifecycle*. 
Tokenized (profile): every path, every date format, the type additions, the cadences, the agent roster, the brief topics, the security queries, the domains.

## 7. Detail-layer folders (a non-vault satellite)

Some material does not belong in a synced vault: spreadsheets, PDFs, raw exports, anything binary or bulky, anything a sync client mangles. Give it a **plain folder outside every vault** (`profile.detail_layers[]`) that mirrors the vault's hub pattern so agents navigate it the same way:

- `README.md` at the folder root is the **router** — read-in-order, a what's-where table with one hub per subfolder, conventions, and how the folder relates to the vaults (template: `templates/detail-folder-router.md`).
- Every subfolder has a `<Folder>.md` **hub** (summary callout, contents, open threads).
- **Relative markdown links**, not wikilinks — it is not a vault. Dated docs carry the date in the name; exact figures are allowed here.
- The home vault keeps a **one-screen spark-notes pointer** (template: `templates/spark-notes-pointer.md`) that abstracts the detail, names the folder, and is refreshed whenever the detail changes. Inbox processors are deny-listed from the folder.

## 8. Provenance & updates (don't copy the engine — version it)

A vault should never hold a full copy of these engine docs — that re-creates duplication-drift the moment the canonical package updates. Instead, three small pieces give you provenance and clean updates:

- **`VERSION` + `CHANGELOG.md`** live in the canonical package. They are the single source of "what changed."
- **A `Build Record`** lives in each vault (`Memory/Build Record.md`, or `_Reference_/System/` if the vault has a reference namespace). It records the version the vault was built from, the profile decisions, a logical pointer to the canonical package, and a "latent capabilities" list. It's a frozen historical record, so it doesn't drift.
- **An optional frozen snapshot** of the package may be stashed in `_Reference_/System/` **only** for a vault that could lose access to the canonical package (a portable export). It must be version-stamped and marked do-not-edit — that's vendoring a pinned release, not cloning a living doc. Vaults that always reach the synced package skip the snapshot.

**Update flow:** read the vault's Build Record (built-from version) → read the canonical `CHANGELOG.md` for entries newer than that → apply the deltas → bump the Build Record. To add a latent capability later (e.g. standalone → satellite), follow the *current* package by reference; don't resurrect a stale local copy.
