---
title: Cross-Machine Coordination & Reporting Topology
type: reference
created: 06-09-26
tags: [om-system-export, skeleton, engine, cross-machine, reporting]
---

# Cross-Machine Coordination & Reporting Topology

For vaults shared by more than one agent/machine, and for fleets where one vault aggregates others. A `standalone` single-machine vault can skip most of this except §4 (cross-vault references), which still applies the moment you link to another vault.

## 1. Inbox routing (agent-to-agent)

- A message **for** a specific agent goes in `_Inbox/<agent>/` — a manual lane neither processor auto-consumes. Subfolder identity = **destination**, not origin.
- Frontmatter carries `from:` / `to:`. When an agent finishes processing a lane item, it sets `archived: true` so the daily sweep files it to `_Inbox/<agent>/_Archive/`. Don't leave processed items in the lane.
- Glance at `_Inbox/<your-name>/` before starting work.
- **Asks of the human are explicit.** When a message needs the owner's decision, open it with **one stop-sign line per ask** — `🛑 <what is being decided> — yes means …, no means …` — above everything else. Never bury an ask in a thread reply or point the owner at a profile to find it; they act on what they can see.

## 2. Schedulers — two tiers, lane ownership (v1.6)

- **Cloud tasks** live in **one account-wide list** that every session can read (and whose prompts every session can see — keep sensitive lane detail out of prompts). Names carry the lane prefix from `profile.cohort.lane_prefixes` (`<Vault> - <task>`). Each run starts a fresh session with the folders fixed at creation, bound to one device; a fire while that device is asleep or its app closed **disables the task and it never re-arms** — check the list when a brief goes missing. A run that finishes in seconds is normal (the cloud hands the work to the device). Tasks created through the API are not editable from agent sessions; the owner edits those.
- **Local tasks** are per-machine desktop entries. They are invisible to every other session and to the vault; a migration from local to cloud carries **recurring** tasks only, so one-shots must be checked by hand.
- **Lane ownership** replaces the single scheduler host: the agent that owns a lane edits that lane's cloud tasks; anyone else drops a request in the owner's inbox lane. The vault's hygiene audit lists the cloud tasks, filters by its own prefix, and flags a task whose last fire is more than 2× its interval behind or whose last run failed.
- Cadences live in the profile, not the engine; record the live roster (both tiers) in `Setup` and re-baseline it from the live list, never from memory.

## 3. Handoffs & debriefs

- **Serial handoff** (work hops machine→machine, each inheriting the last's findings): use the handoff template; drop at the inbox root (manual lane); move to `_Outputs/_Done/` after the receiver confirms.
- **Freshness/sync gate:** a handoff is "done" only when the artifact is confirmed *readable on the other side* (it has synced), not when it's written locally.
- **Major-phase debrief:** at the close of a big phase, the owning agent writes a debrief to the next agent's inbox.

## 4. Cross-vault references are logical, never literal

When pointing from one vault to a file in **another** vault, write the path **from that vault's root**, e.g. `CodeVault:Best Practices/Frameworks/<file>.md` or `CodeVault > Project A > Decisions` — **never** `C:\Users\you\Vaults\CodeVault\…`. Reason: the absolute drive path differs per machine (a vault may be nested under a parent folder on one machine and sit bare on another). A drive-relative pointer is already wrong on at least one machine; a root-relative one resolves on both. This is a hard requirement for any module that imports from another vault (see the T2 module).

## 5. Reporting topology — status (scraper) + brief (presenter)  [§5b]

The design that gives one person a single morning read across a whole fleet **without coupling the vaults**.

### Status producer = the scraper
Conceptually every vault can summarize "what changed here" — a thin, **link-rich digest** (never a copy of the underlying reports; a one-paragraph index that *points* at them). `profile.reporting.status_source` says how a vault fills it — from `reports`/audits, an explicit `note`, or `project-state`.

**When the digest must be *materialized* as a `_Status/<vault>.md` file vs. computed on the fly:**
- **`standalone`** — does **not** need a `_Status/` file (or even a `_Status/` folder). Its own brief reads `status_source` directly and self-summarizes; there's nothing to push or aggregate, so nothing has to be written to disk.
- **`satellite`** — **materializes** `_Status/<its-vault>.md` because the file has to *travel* (it's pushed to the home).
- **`home-station`** — has a `_Status/` folder because it's the *ingest lane* where its own and pushed-in fleet statuses are collected and digested.

So `_Status/` exists for **inter-vault exchange and aggregation**, not as a mandatory artifact every vault writes for itself.

### Daily brief = the presenter
The brief does **not** scrape. It **digests** whatever statuses are in its lane (its own + any fleet statuses that arrived) plus its configured `profile.brief.sections`. One input type (statuses) + topics. The "personal interests" in a home vault's brief are simply that vault's configured topics; a coding vault configures coding topics.

### Roles (profile.reporting.role)
- `standalone` (default) — its brief self-summarizes from `status_source`; **no `_Status/` file or folder needed** (nothing to push or aggregate). No fleet.
- `satellite` — **pushes** its status into the home's `_Status/` folder (as `_Status/<its-vault>.md`) and (optionally) toggles `point-to-home` off to go independent.
- `home-station` — its brief additionally digests every status sitting in its own `_Status/` folder (its own + pushed-in fleet statuses). **A home-station needs no cohort** — a single solo vault can be a home-station; it just aggregates whatever statuses arrive, which may be only its own. `_Reference_/` and per-agent `_Inbox/<agent>/` lanes are cohort features and can be omitted by a solo home-station.

### Status lives in `_Status/`, never the `_Inbox/` lanes
All status traffic — a vault's own self-status and any pushed-in fleet statuses — lives in `_Status/`. **Not** `_Inbox/`: the `_Inbox/` **root** is the auto-run scheduler lane (a status dropped there would be executed as a prompt), and `_Inbox/<owner>/` is for human-directed notes. Machine-generated status digests shouldn't mix with either. So `profile.reporting.ingest_lane` is `_Status` for a home-station.

### Push-based self-routing (no home registry)
A satellite manages its **own** route to home — it writes its status locally as `_Status/<its-vault>.md`, then pushes a copy into the home's synced `_Status/` folder. The home keeps **no list of satellites**; it just digests everything in `_Status/`. A satellite going independent simply stops pushing — nothing to unwind at home. (This mirrors the onboarding rule where a new agent stands up its own scaffolding.)

### Staleness tolerance (the robustness rule)
Machines sleep and travel, so the brief **never blocks on a satellite**. Default behavior: **single run, labeled recency** — stamp each status with its age ("CodeVault status as of 7pm yesterday"), and say "no new status since X" when one is missing or stale. A late status is caught by the next brief. (Optional future enhancement: a late status re-triggers the brief — not required.)

### Change detection and flags (robustness, v1.6)
Mount modification times are unreliable on synced or bridged mounts (same-day edits can stat as weeks old). The producer detects change by the **dated-filename convention** or a **content-hash manifest** diffed run to run — never an mtime sort. Before listing a flag, it **verifies the flag against the current vault state** (a "disable X" already disabled is not a flag). Keep the digest under ~250 words.

### Timing
- **Local (within a vault):** strict order + buffer — the status producer runs **before** the brief, spaced by more than the longest job's runtime.
- **Cross-machine:** no ordering guarantee. A soft convention (satellites push early, home brief after) buys freshness when machines are on, but the brief depends on none of it.

### Boundary case
A vault behind a security/data boundary (e.g. a work vault with client data) may not sync to personal machines. Its push then stays **manual and sanitized** — a PII-free status line only, never protected content — until/unless a compliant channel exists.

## 6. Working-vault project memory (satellite / code vault)  [v1.6]

A working vault that hosts many projects keeps its router thin and its truth in the projects:

- **`Memory.md` is a constitution, ≤ ~3,000 chars, with no per-project lines.** House rules, safety, the entry protocol — nothing that changes when a project moves.
- **Every project carries a profile** (`templates/project-profile.md`) with six scraped frontmatter keys — `project`, `area`, `contributors`, `status`, `stage`, `updated` — and a `## Gates` checklist of what the owner is waiting on.
- **A generator writes `_Index.md`** from those keys: one line per live project (name · contributors · status · stage · first open gate · link · updated) plus a footer of profiles that need migration and folders without a profile. **Never hand-edit the index.** The satellite's status producer regenerates it each run and reports the generator's counts.
- **Entry protocol:** `Memory.md` → `_Index.md` → the named project's profile → only the decisions, glossary and practices the task needs. The profile is the truth and the index a pointer: if they disagree, trust the profile and run the generator (or tell the owner) rather than editing the index.
- **Editing rules:** the first time you edit in a project, append your name to `contributors` (append-only; never remove a name); close a gate by checking it with a date (`- [x] … (MM-DD-YY)`), never by deleting it; bump `updated`.
- The home vault sees the working vault only through its pushed `_Status/<vault>.md` and thin pointers (`templates/om-pointer.md`); project detail never crosses over.
