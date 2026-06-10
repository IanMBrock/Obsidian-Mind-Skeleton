# OM System Skeleton — Changelog

Every instantiated vault records the version it was built from (its Build Record). To update a vault, read the entries between its built-from version and the current `VERSION`, and apply the deltas (procedure: `UPDATE-GUIDE.md`).

**Deltas are written as generic forward-migrations.** Each states the engine-level *end state* and the transition to reach it, in tokenized terms — never instance or owner values (e.g. "the ingest lane," not "`_Inbox/<someone>`"). Apply the transition to whatever your vault currently has; don't assume it matched any specific prior state verbatim. A fresh build at the current version skips the changelog entirely — it's already at the end state.

## v1.5 — 06-10-26
Migration — clarifies the standalone reporting rule and four instantiation details (from the second build test).

- **`_Status/` is for inter-vault exchange only.** A `standalone` vault needs no `_Status/` file or folder — its brief self-summarizes from `reporting.status_source`. Only a `satellite` (materializes its status to *push* it) or a `home-station` (collects/aggregates statuses) uses `_Status/`. Resolves the earlier "the producer runs in every vault" ambiguity.
- **Windows path escaping** noted on `profile.paths.vault_root` — use forward slashes or escaped backslashes (a single `\` is a YAML escape).
- **Derived (not asked) values documented** — `paths.username` (from the environment) and the weather `zip`/`nws_point` (from `identity.location`; verify the NWS point against api.weather.gov before the first brief).
- **Root `_Inbox/` degrades to a manual intake lane** when no scheduler/processor is installed (noted in ENGINE-SURFACE).

## v1.4 — 06-10-26
Migration — adds the update procedure and pins two under-specified conventions (from the first update test).

- **`UPDATE-GUIDE.md` added** — the step-by-step for bringing an existing vault current: infer version (or read the Build Record) → read deltas → apply to live surfaces → update Build Record → verify. Codifies the **append-only-history exemption** (never retro-edit decision/friction logs) and the **un-deletable-mount tombstone fallback** (`_DEPRECATED.md` when a folder can't be removed).
- **Build Record location pinned** — it lives at the vault root (now shown in the ENGINE-SURFACE tree).
- **`<MM Month>` folder format pinned** — `06 June` (zero-padded number + space + month name), with an example in ENGINE-SURFACE.
- **CHANGELOG deltas reworded** as generic forward-migrations (engine end-state + transition, no instance/owner values), and this header documents that convention.

## v1.3 — 06-10-26
Migration — the `Memory.md` router now lives at the vault **root** (previously nested in `Memory/`).

- **`Memory.md` router moved to the vault root**, with `Memory/` kept as a sibling folder for its sub-files (`Profile.md`, `Setup.md`, `Active.md`). Root placement is the cold-start beacon — the discoverable entry point a fresh agent / the pre-flight finds at the top of the vault.
- **Clarified the bootstrap mechanism:** there is no Cowork built-in that auto-reads a file named `Memory.md`, and no `CLAUDE.md` is required — the "read it first" behavior is convention (orientation ritual + the file's self-declaring header). Root placement matters for *discoverability*, not resolution. Recorded as a note in ENGINE-SURFACE; updated guide Step 2 (tree + prose).

## v1.2 — 06-10-26
Migration — the daily brief now lives in a root-level `_Daily Brief_/` folder (previously routed under `Generated/Briefings/`).

- **Daily brief gets a root-level home.** Routing now sends the daily brief to **`_Daily Brief_/<YYYY>/<MM Month>/`** (leading-underscore root folder → sorts to top, easy for the human, and the spot the dashboard reads). `Generated/Briefings/` is reserved for other, non-daily briefings. Restores OM's own convention, which v1.0 had collapsed. Updated across ENGINE-SURFACE (tree + routing rule), the guide Step 2 tree, the `profile.brief` comment, and the Home-MOC template (also corrected its fleet-status pointer to `_Status/`).

## v1.1 — 06-10-26
Migration batch — ten changes from the first instantiation test.

- **Reporting lifecycle unified in `_Status/`.** `reporting.ingest_lane` default changed `_Inbox` → `_Status` (the `_Inbox` root is the auto-run scheduler lane; statuses must not land there). A satellite now writes `_Status/<vault>.md` locally, then pushes a copy into the home's `_Status/`. The brief digests the `_Status/` folder.
- **Home-station without a cohort** is now explicitly supported and described (a solo vault can be a home-station; `_Reference_/` and per-agent inbox lanes are optional cohort features).
- **Permanent-note naming exemption** added — `Memory.md` + siblings, `Home.md`/MOCs, project hubs, and `_Status/<vault>.md` keep stable names; the dated pattern applies only to generated artifacts.
- **Tree** now shows `Home.md` and `profile.yaml` at the vault root; `profile.yaml` is referenced **by path, not a wikilink**.
- **Must-ask / must-decide flags:** `identity.location` + `timezone` (gate feeds) and `environment.cloud_synced_machines` (file-safety posture); guide Step 0 forces them up front.
- **Guide** now enumerates creating `Home.md`, `_Status/<vault>.md`, and `Latest Scan.md`; and omits `paths.scheduled_tasks_dir` until a scheduler host exists (any role).
- **Added:** `VERSION`, this `CHANGELOG.md`, `templates/build-record.md`, and the engine "Provenance & updates" section + guide Step 9.

## v1.0 — 06-09-26
Initial portable skeleton, extracted from the OM System Export Phase 2 engine surface.

- Engine surface: folder skeleton, metadata contract, the four pipelines, naming pattern.
- Cross-machine coordination + reporting topology (§5b status/brief).
- Security subsystem (optional) + file read/write safety (mandatory).
- Cohort onboarding ritual (self-bootstrap competency test + friction log).
- T1 project templates + the T2 engineering module (imported by reference).
