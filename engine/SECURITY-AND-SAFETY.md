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

This system runs on synced/sandboxed file mounts where a shell read can serve a **stale or clipped view** of a file that is actually whole on disk. Getting this wrong is the one path to real data loss, so it's a hard rule, not a tip.

### The two failure modes
1. **Read-staleness (common, harmless until acted on).** A `bash`/shell read returns an old or truncated view because it reads through a cache (e.g. an rclone vfs cache with a ~1h TTL). The file on disk is fine.
2. **Write-loss (rare, real).** A write doesn't durably land (cloud-sync race, non-atomic write). This is the dangerous one, and it's worst on `profile.environment.cloud_synced_machines`.

### The rules
- **The harness `Read`/`Edit`/`Write` tools are the deterministic fresh-read primitive** — they bypass the cache `bash` reads through. `profile.environment.default_read_truth: harness-Read`.
- **For anything load-bearing or pre-destructive, read through the harness, not `bash`.** Use `bash` for bulk/non-critical scans; harness-verify any real suspect before acting on it.
- **Never write back a view you got from a single `bash` read** (restore/overwrite/dedupe off stale content). Writing back a stale view is what turns the harmless ghost into actual corruption.
- **Durable writes** for anything critical: write-temp → fsync → atomic replace → fsync the directory. On cloud-synced machines, confirm the write is readable back through the harness before trusting it.

### One-line version for a cold agent
> Trust the harness for reads that matter; treat `bash` reads as possibly-stale; never overwrite a file based on a single `bash` read.
