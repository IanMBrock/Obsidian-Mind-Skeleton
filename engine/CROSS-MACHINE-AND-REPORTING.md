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

## 2. Scheduler-host pattern (machine-local by request)

Schedulers are **per-machine and not synced**. Exactly one machine — `profile.cohort.scheduler_host` — owns them. Any other agent that needs a schedule added/changed drops a request in the host's inbox lane; the host applies it. This keeps a single source of truth for cadences and avoids duplicate jobs firing on two machines.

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

### Timing
- **Local (within a vault):** strict order + buffer — the status producer runs **before** the brief, spaced by more than the longest job's runtime.
- **Cross-machine:** no ordering guarantee. A soft convention (satellites push early, home brief after) buys freshness when machines are on, but the brief depends on none of it.

### Boundary case
A vault behind a security/data boundary (e.g. a work vault with client data) may not sync to personal machines. Its push then stays **manual and sanitized** — a PII-free status line only, never protected content — until/unless a compliant channel exists.
