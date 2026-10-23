---
title: OM System Skeleton — Instantiation Guide
type: how-to
created: 06-09-26
tags: [om-system-export, skeleton, how-to, onboarding]
---

# Instantiation Guide

Goal: turn an empty Obsidian vault into a working instance of this system. This guide assumes you have **only this package and an empty vault** — no prior knowledge of the source system. If a step makes you guess, that's a defect — note it in your friction log (Step 7).

## Step 0 — Prerequisites

- An empty Obsidian vault (or a folder you'll open as one).
- This `OM System Skeleton/` package, readable.
- Decide the vault's **primary domain** in one phrase (e.g. "solo game-dev workspace," "household knowledge base," "work/ops vault"). The domain shapes the profile.
- Decide the vault's **reporting role**: `standalone` (most vaults), `home-station` (the one vault that aggregates a fleet and you read each morning), or `satellite` (reports up to a home-station). If in doubt, `standalone`. A **home-station needs no cohort** — a solo vault can be a home-station that aggregates only its own status today and gains fleet statuses later.
- **Ask the user four things up front** — a fresh instantiation has no other source for them: (1) **location** and (2) **timezone** (these gate the weather/regional feeds), (3) **whether this vault's folder is on cloud sync** (it sets the file-safety posture — don't leave `cloud_synced_machines` blank by guess), and (4) **which environment the agents run in** — cloud session + device bridge, mounted sandbox, or native shell (it picks the file-safety mode; SECURITY-AND-SAFETY Part B).

## Step 1 — Fill the profile

Copy `profile.template.yaml` → `profile.yaml` (keep it at the vault root or in `Memory/`). Fill every `<PLACEHOLDER>`. Rules:

- `paths.vault_root` is the **only** place an absolute path belongs. Everything else references it.
- Leave `domains: []` empty — it's emergent, not declared up front.
- Delete any block you don't need (`cohort` for a single-machine vault; `security` if you won't run threat scans; `brief.enabled: false` if no daily brief).
- For cross-vault links, you'll use logical refs (`OtherVault:Folder/Note.md`), never `C:\…` or `G:\…`.
- `profile.yaml` lives at the vault root (or `Memory/`) and is referenced **by path, not a wikilink** — a `.yaml` won't reliably resolve as `[[profile]]`.
- Omit `paths.scheduled_tasks_dir` until a scheduler host actually exists (true for any role, not just cohorts).
- **Derived, not asked:** `paths.username` comes from the environment/session; the weather `zip`/`nws_point` are derived from `identity.location` (verify the NWS point at api.weather.gov before the first brief). On Windows, write `vault_root` with forward slashes or escaped backslashes.
- **A `standalone` vault needs no `_Status/`** — its brief self-summarizes from `reporting.status_source`. Only `satellite`/`home-station` use `_Status/`.

## Step 2 — Stamp the folder skeleton

From `engine/ENGINE-SURFACE.md`, create the folder tree. The leading-underscore folders sort to the top and are pipeline plumbing; the rest are content homes. At minimum:

```
<vault_root>/
  Memory.md          ← always-read ROUTER at vault ROOT (cold-start beacon) — read first
  Memory/            ← the router's sub-files: Profile/Setup/Active (fleet ledger)/Bulletins (boot notices)
  _Inbox/            ← scheduler input lane (root) + one subfolder per agent (cohort vaults)
  _Daily Brief_/     ← root-level daily briefs, <YYYY>/<MM Month>/ (human + dashboard facing)
  _Outputs/          ← + _Done/ archive
  Generated/         ← Reports/ Briefings/ Drafts/ (+ each one's Archive/) — NOT daily briefs
  _Reference_/       ← per-machine snapshots (cohort vaults) + _Archive
  Areas/             ← your content lives here (Projects/, plus emergent domains)
  _Status/           ← (home/satellite) status notes
```

Create `Memory.md` **at the vault root** as the always-read router first (copy the structure described in ENGINE-SURFACE; drop in your `profile` snapshot) — root placement is what makes it the cold-start beacon. Then create its sub-files inside the `Memory/` folder: `Profile.md`, `Setup.md`, `Active.md` (the fleet ledger — never a boot read), and `Bulletins.md` (from `templates/bulletins.md`).

Then explicitly create these (each has a template; they're permanent notes, exempt from the dated naming pattern):
- `Home.md` — the vault MOC / landing, at the vault root (from `templates/home-moc.md`).
- `_Status/<vault>.md` — this vault's own status note (from `templates/status-note.md`), if `reporting.role` is `home-station` or `satellite`.
- `Areas/Security/Latest Scan.md` — the scan-result note the brief reads, if the `security` block is enabled.

## Step 3 — Wire the metadata contract

Adopt, vault-wide, from ENGINE-SURFACE:

- YAML frontmatter on every generated file, including `archived: false`.
- The `Title--MM-DD-YY` naming pattern (date format from `profile.conventions`).
- The curated `type` vocabulary as your starting set; add domain types only as needed.
- The `archived: true` → daily-sweep lifecycle (don't use the deprecated checkbox pattern).

## Step 4 — Stand up the pipelines

Following ENGINE-SURFACE + CROSS-MACHINE-AND-REPORTING:

- **Inbox pipeline:** root `_Inbox/` is auto-consumed; `_Inbox/<agent>/` lanes are manual. Processing an item flips `archived: true`.
- **Memory pipeline:** durable → Profile/Setup; in-flight → Active (the fleet ledger); cross-cohort notices → Bulletins. Append, don't restructure; never rewrite a memory file in full. Boot is lane-scoped — the ledger is read by the brief and the pruner, not at orientation.
- **Scheduler pipeline:** (if you have schedulers) name cloud tasks with the lane prefix, record both tiers (cloud + local) in `Setup` from the live list, and let the lane owner edit its lane's tasks; others request via the owner's inbox lane. Space jobs by more than the longest job's runtime.
- **Archive pipeline:** a daily sweep moves `archived: true` files to the matching `_Archive`/`_Done` folder.

## Step 5 — Reporting topology (only if home-station or satellite)

From CROSS-MACHINE-AND-REPORTING §5b:

- Every vault runs a **status producer** that scrapes its recent activity into a thin, link-rich `_Status/<vault>.md` (the *scraper*).
- A **satellite** writes its own `_Status/<vault>.md`, then pushes a copy into the home's `_Status/` folder (self-routing; the home keeps no registry). Status lives in `_Status/`, never the `_Inbox/` lanes.
- A **home-station** runs a **daily brief that is a presenter**: it digests whatever statuses are in its `_Status/` folder (its own + pushed-in fleet) + its configured `brief.sections`, stamps each status with its age, and says "no new status since X" when one is stale. It never blocks on a satellite.

## Step 6 — Projects + modules

- Default new projects to **T1**: a `project-profile`, a `decision-log` (the core), and a status line. Use the `templates/`.
- Only attach the **T2 engineering module** to a project that meets the bar (delegated executor + verification). The module is imported by reference — see `modules/engineering-t2/README.md`. Do **not** copy the framework into this vault.

## Step 7 — Friction log (the deliverable)

As you go, keep `Areas/Projects/Skeleton Pilot/Friction Log--<date>.md`: every ambiguity, every place you had to guess, every missing step, every token that didn't map cleanly. This log is the primary output of an instantiation test — it's how the skeleton improves.

## Step 8 — Verify

- No literal foreign-drive paths anywhere except `profile.paths`.
- `Memory.md` reads as a coherent entry point for a cold agent.
- The four pipelines each have a home folder and a rule.
- Create one real note end-to-end (frontmatter, naming, archive flip) and confirm it flows.
- Cross-vault links (if any) are logical, not absolute.

## Step 9 — Build record (provenance)

Write a **Build Record** from `templates/build-record.md` to `Memory/Build Record.md` (or `_Reference_/System/` if the vault has a reference namespace). Stamp the skeleton `VERSION` you built from, the date, the profile decisions (role, subsystems, cohort, domains), a logical pointer to the canonical package, and a "latent capabilities" list for what the vault could become later. Do **not** copy the engine docs in — this record plus the package's `CHANGELOG.md` is all a future update needs. (Optional: if this vault may lose access to the canonical package, stash a version-stamped, do-not-edit snapshot of the package in `_Reference_/System/`.)
