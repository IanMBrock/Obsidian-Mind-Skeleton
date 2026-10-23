# OM System Skeleton — Changelog

Every instantiated vault records the version it was built from (its Build Record). To update a vault, read the entries between its built-from version and the current `VERSION`, and apply the deltas (procedure: `UPDATE-GUIDE.md`).

**Deltas are written as generic forward-migrations.** Each states the engine-level *end state* and the transition to reach it, in tokenized terms — never instance or owner values (e.g. "the ingest lane," not "`_Inbox/<someone>`"). Apply the transition to whatever your vault currently has; don't assume it matched any specific prior state verbatim. A fresh build at the current version skips the changelog entirely — it's already at the end state.

## v1.6 — 10-23-26
Migration batch — four months of live operation in the source system (memory isolation, boot guardrails, cloud sessions and cloud schedulers, working-vault project memory, detail-layer folders). Apply in order; each is independent of the others.

- **Memory isolation (the "memory-bleed" fix).** `Memory/Active.md` becomes the **fleet ledger**: read by the brief and the pruner, **never at agent boot**. Pre-flight is **lane-scoped** — an agent boots from the router, its own `_Inbox/<agent>/` lane, its own `_Reference_/<agent>/` namespace, and a new **`Memory/Bulletins.md`**: a small board of true cross-cohort notices only (freezes, retirements, convention changes; each item carries `audience`, date and a remove-by date; hard cap ~2,000 chars; removed when expired). **Shared-memory rules:** shared surfaces are written in the third person; what an agent reads there is shared fact, never its own observation, and doesn't count as independent evidence; judgment tasks answer **blind-first** (native evidence, logged, then priors). **Char caps** on the ledger (entry ≤ ~1,500 · in-motion section ≤ ~15,000 · file ≤ ~30,000); the pruner compacts to the pattern *"shipped — one line — canonical link — the live gate"* and routes anything needing a decision to the **owning agent's lane as a flags note** rather than editing the ledger blindly; it never edits Bulletins. Transition: create `Memory/Bulletins.md` (template added), move true notices into it, strip the ledger from every boot/orientation path, add the rules to `Setup`.
- **Boot guardrails vs task-scoped refreshers.** The pre-flight roster gains two columns per agent: **boot guardrails** (unconditional — loaded whether or not a task is named; a lane-bound agent's satellite-vault hard-stops go here) and **task-scoped refreshers** (lazy — loaded when a task touches that vault). A deferred refresher is **reported, never silent** (`Deferred: <file> — load before first <vault> task`) and re-fires as the first step of the first task that touches the vault. The pre-flight report always carries `Guardrails loaded:`, `File safety:` and `Deferred:` lines. Transition: add the two columns to `profile.cohort.agents[]` and the roster; add the three lines to the report shape.
- **File safety: three environments replace the single harness-Read rule.** (A) **Cloud session + device bridge** — the harness `Read`/`Edit`/`Write` reach only a cloud container; the vault is reachable only through a device shell and bridge tools, and staleness is **write-path-dependent**: a file written through the device shell reads back fresh (do vault edits there); a file pushed through the commit path reads ~one commit stale and no read bypasses it (confirm with a throwaway flush-commit, then read); never write a device-read view back. (B) **Mounted sandbox** — the v1.5 rule (harness `Read` is the fresh-read primitive; shell reads are suspect). (C) **Native shell** — exempt. Pre-flight settles the mode once at boot and reports it. `profile.environment.default_read_truth` now takes `device-shell | harness-Read | native`. Transition: rewrite the safety note in `Setup` and every agent snapshot; add the mode line to the pre-flight report.
- **Schedulers: two tiers replace "per-machine and not synced".** **Cloud tasks** live in **one account-wide list** every session can read: names carry a lane prefix (`<Vault> - `), each run is a fresh session with folders fixed at creation and bound to a device, a fire on an absent device disables the task (it never re-arms), a run that finishes in seconds is normal (the cloud hands the work to the device), and tasks created through the API are not editable from agent sessions. **Local tasks** are per-machine desktop entries invisible to every other session; a migration from local to cloud carries recurring tasks only — check one-shots by hand. The scheduler-host request pattern survives as **lane ownership**: the lane's agent edits that lane's cloud tasks; others request. Transition: replace `profile.cohort.scheduler_host` with `profile.cohort.lane_prefixes`; rewrite the scheduler section of `Setup` from the live list; add a task-health check (list, filter by prefix, flag stale fires) to the hygiene audit.
- **Skills are account-level for cloud sessions.** A cloud session loads only the skills saved under the owner's account; vault-local `.claude/skills/` folders are the **canonical source copies** (file-over-app) and what native-shell agents read. Agents change a skill by proposing the full file; the owner saves it. Transition: reword the skills section of `Setup` and any "copy to `~/.claude/skills`" instructions as native-shell-only.
- **Working-vault project memory (satellite / code vault).** A working vault's `Memory.md` is a **≤ ~3,000-char constitution with no per-project lines**. Each project carries a profile with six scraped frontmatter keys (`project`, `area`, `contributors`, `status`, `stage`, `updated`) and a `## Gates` checklist; a generator writes `_Index.md` from them (**never hand-edited**). Entry protocol: `Memory.md` → `_Index.md` → the named project's profile; the profile is the truth, the index a pointer. Editing rules: `contributors` is append-only; a gate is closed by checking it with a date, never deleted; bump `updated`. The satellite's status producer regenerates the index. Transition: `templates/project-profile.md` gains the six keys and the Gates section; CROSS-MACHINE §6 added.
- **Detail-layer folders (a non-vault satellite).** Material that doesn't belong in a synced vault (spreadsheets, PDFs, raw exports, anything binary or bulky) lives in a **plain folder outside any vault**, mirroring the hub pattern: a `README.md` router (read-in-order, what's-where table, conventions, how it relates to the vaults) and a `<Folder>.md` hub per subfolder, relative markdown links (not wikilinks), numbers allowed. The home vault keeps a **one-screen spark-notes pointer** that abstracts the detail and names the folder; inbox processors are deny-listed from the folder. Transition: templates `detail-folder-router.md` and `spark-notes-pointer.md` added; ENGINE-SURFACE §8 added; `profile.detail_layers[]` added.
- **Status-producer robustness.** Mount modification times are unreliable on synced/bridged mounts: detect change by the dated-filename convention or a content-hash manifest, never an mtime sort; verify a flag against the current vault state before relaying it; keep the digest under ~250 words. Transition: add to CROSS-MACHINE §5b.
- **Asks of the human are explicit.** An agent-to-agent message that needs the owner's decision opens with one stop-sign line per ask (🛑 what is being decided, what yes / no means) — never buried in a thread reply or delegated to a profile link. Transition: add to CROSS-MACHINE §1.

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
