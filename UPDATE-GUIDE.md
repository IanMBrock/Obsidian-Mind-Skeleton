---
title: OM System Skeleton — Update Guide
type: how-to
created: 06-10-26
tags: [om-system-export, skeleton, how-to, update]
---

# Update Guide

How to bring an **already-instantiated** vault current with a newer version of the skeleton. (For a brand-new vault, use `INSTANTIATION-GUIDE.md` instead — a fresh build at the current version needs none of this.)

## Step 1 — Determine the vault's current version

- **If a `Build Record.md` exists** (vault root): read its **built-from / last-updated version**. Done.
- **If there's no Build Record** (a pre-versioning vault): **infer** the version from the vault's state. Each changelog entry changed a distinct, observable artifact, so the layout pins the version — e.g. no `Memory/Bulletins.md` is pre-v1.6, a router at `Memory/Memory.md` is pre-v1.3, a brief under `Generated/Briefings/` is pre-v1.2, an `_Inbox`-based reporting ingest lane is pre-v1.1. Take the **oldest** tell as the floor. When inference is clean (several tells agree), proceed; when it's ambiguous (e.g. a version that only changed prose), ask the user.

## Step 2 — Read the deltas

Open `CHANGELOG.md` and read every entry **newer than** the vault's current version, up to the current `VERSION`. Each delta is a generic forward-migration: an engine end-state plus the transition to reach it. You apply the transition to whatever the vault currently has — don't expect it to match a prior state verbatim.

## Step 3 — Apply each delta to LIVE surfaces only

Edit live configuration and structure: `profile.yaml`, the `Memory.md` router and `Memory/` files, `Home.md`, folder layout, routing, templates in use.

> [!important] Append-only history is exempt — never retro-edit it
> Decision logs, friction logs, and other dated/append-only artifacts are **frozen history**. They legitimately contain old paths and old decisions. Do **not** rewrite them to the new layout — only edit live surfaces, and *append* a new dated entry where a log should record the update. Rewriting history is a correctness bug, not a cleanup.

> [!note] If the mount can't delete a folder
> Some mounts deny directory removal (file *moves* still work). If a delta retires a folder you can't delete, **tombstone** it: leave a short `_DEPRECATED.md` note inside pointing at the replacement, rather than forcing the removal. The update should degrade predictably, not stall.

## Step 4 — Update the Build Record

- If one exists, **append** a dated update entry: `vX → vY`, with a one-line summary of deltas applied.
- If none existed, **create** one (`templates/build-record.md`, at the vault root) stamped *built-from* = the inferred version and *updated-to* = current, and note the inference basis.

## Step 5 — Verify

Re-run the relevant `INSTANTIATION-GUIDE` Step 8 checks against the **new** end-state: no stale pointers on live surfaces (history excepted), correct frontmatter, each delta's destination reached, cross-vault refs still logical.

## Step 6 — Update Friction Log

Keep an `Update Friction Log--<date>.md` (companion to any build-time friction log, which stays frozen): anything ambiguous, any delta that didn't map cleanly, any mount limitation. This feeds the next skeleton version.
