---
title: Security Subsystem & File Read/Write Safety
type: reference
created: 06-09-26
tags: [om-system-export, skeleton, engine, security, safety]
---

# Security Subsystem & File Read/Write Safety

Two independent things bundled here: an optional **threat-scan subsystem**, and a **non-optional file-safety rule** every agent in every vault must follow.

## Part A — Security subsystem (optional)

Delete `profile.security` to skip it. When enabled:

- **Two-folder filing.** Threats live in `Areas/Security/` as `Active/` vs `Resolved/`, each note carrying a frontmatter schema (severity, source, status, dates). Moving a threat to resolved is a frontmatter + folder change.
- **Daily two-part scan loop.** (1) Review open/active threats for changes; (2) run a fresh scan against `profile.security.scan_queries` filtered to `profile.security.stack_watchlist` (the tech the owner actually runs). Results land in `Areas/Security/Latest Scan.md`, which the daily brief's security section reads.
- **Scheduler shape** is engine; the **queries and watch-list are profile** — they're entirely owner-specific.

## Part B — File read/write safety (MANDATORY, all vaults)

Agents read and write vault files through one of **three environments**, and the fresh-read primitive differs in each. Getting this wrong is the one path to real data loss, so it's a hard rule, not a tip. The orientation ritual (pre-flight) settles the environment **once at boot** and reports it as a `File safety:` line.

### A — Cloud session + device bridge (the common case for hosted agents)
The harness `Read` / `Edit` / `Write` tools reach only a cloud container; **no vault is mounted there.** The vault is reachable only through a **device shell** and bridge tools on the owner's machine, and staleness is **write-path-dependent**:
- a file **written through the device shell** (a heredoc, a short script, in-place edits) **reads back fresh** — do vault edits there;
- a file **pushed through the commit path** reads **~one commit stale**, and no read bypasses it (every read path, and even `stat`/mtime, agrees on the stale bytes) — confirm only with a throwaway **flush-commit, then read**;
- **never write a device-read view back** over the file.
`profile.environment.default_read_truth: device-shell`.

### B — Mounted sandbox (the v1.5 rule)
The harness can open vault paths directly, but shell reads go through a cache that can serve a **stale or clipped view** of a file that is whole on disk. Here the harness `Read` is the deterministic fresh-read primitive; use `bash` for bulk scans and harness-verify any real suspect before acting on it. `default_read_truth: harness-Read`.

### C — Native shell (local CLI agents)
No bridge, no cache layer: the shell is the truth. `default_read_truth: native`.

### Rules that hold in every environment
- **Never write back a view obtained from a single suspect read** (restore / overwrite / dedupe off stale content). Writing back a stale view is what turns a harmless ghost into corruption.
- **Never rewrite a memory file in full.** Whole-file rewrites truncate mid-generation on long files; use append mode or exact-string replace, verify after each change, and `tail` the file to confirm it ends with a complete sentence.
- **Durable writes** for anything critical: write-temp → fsync → atomic replace → fsync the directory. On cloud-synced machines (`profile.environment.cloud_synced_machines`), confirm the write reads back before trusting it.
- The two historical failure modes still apply underneath: **read-staleness** (common, harmless until acted on) and **write-loss** (rare, real, worst on cloud-synced machines). Only the second loses data; conflating them sends the fix the wrong way.

### One-line version for a cold agent
> Settle which environment you're in at boot. Cloud + bridge: edit through the device shell, flush-commit before trusting a pushed file, never write a device-read view back. Mounted sandbox: trust the harness for reads that matter. Native shell: the shell is the truth. Everywhere: never overwrite a file from a single suspect read, and never rewrite a memory file in full.
