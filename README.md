---
title: OM System Skeleton — README
type: reference
created: 06-09-26
status: v1.6
tags: [om-system-export, skeleton, engine, reference]
---

# OM System Skeleton

A portable, content-free version of the Obsidian Mind (OM) operating system: the **engine** (folder skeleton, metadata contract, pipelines, cross-machine + reporting shapes, security/project/navigation patterns, cohort onboarding, memory-safety rules) with every instance value replaced by a `profile.*` token.

You stand up a new vault by filling **one profile** and stamping the engine against it. The engine never changes between vaults; only the profile does.

## The model in one breath

> **Engine = the abstract base class. Profile = the concrete instance. Domains = subclasses that emerge as a vault matures.**

Everything reusable lives in `engine/` and `templates/` and refers to values by token (`profile.paths.vault_root`, `profile.cohort.agents[]`, …). Everything specific to *your* setup lives in one filled-in `profile.yaml`. Add a machine, change a date format, point the daily brief at different topics — you edit the profile, never the engine.

## What's in this package

```
OM System Skeleton/
  README.md                     ← you are here
  VERSION                       ← the package version (each vault records which it was built from)
  CHANGELOG.md                  ← what changed between versions (drives vault updates)
  profile.template.yaml         ← the blank instance; copy → profile.yaml and fill it
  INSTANTIATION-GUIDE.md        ← step-by-step: fill profile → stamp a NEW vault → verify
  UPDATE-GUIDE.md               ← bring an EXISTING vault current with a newer version
  engine/
    ENGINE-SURFACE.md           ← folder tree + metadata contract + the four pipelines + naming
    CROSS-MACHINE-AND-REPORTING.md  ← inbox routing, host-request, handoffs, cross-vault refs, status/brief topology (§5b)
    SECURITY-AND-SAFETY.md      ← security subsystem + the three-environment file read/write safety rule
    COHORT-ONBOARDING.md        ← the parameterized onboarding ritual (self-bootstrap competency test + friction log)
  templates/
    project-hub.md              ← a project's landing note
    project-profile.md          ← the one-paragraph "what/why/scope" anchor (T1 core)
    decision-log.md             ← append-only "why we chose X" log (T1 core — the non-negotiable artifact)
    om-pointer.md               ← the thin pointer a working vault leaves in the home vault
    status-note.md              ← a vault's self-report (the scraper output the brief digests)
    home-moc.md                 ← the home map-of-content / dashboard landing
    build-record.md             ← provenance: which version built this vault + latent capabilities
    bulletins.md                ← Memory/Bulletins.md — the cross-cohort notice board read at boot (v1.6)
    spark-notes-pointer.md      ← the one-screen note a vault keeps for a detail-layer folder outside it (v1.6)
    detail-folder-router.md     ← README router for a detail-layer folder (v1.6)
  modules/
    engineering-t2/
      README.md                 ← the T2 heavy-methodology module, imported BY REFERENCE (never copied)
```

## How the pieces relate

- **Profile** drives both the methodology *and* the dashboard — one object, two consumers.
- **Engine surface** (`engine/`) is the agnostic machinery. Read these to understand what the system *does*; they cite `profile.*` tokens wherever a value would differ per vault.
- **Templates** are copy-paste stamps for day-to-day notes. They carry `{{tokens}}` you fill at creation.
- **Modules** are opt-in heavy add-ons (currently just the engineering T2 framework). A module is a **thin manifest that points at canonical sources by logical path — it never ships a copy of them.**

## Project methodology is tiered (don't apply the heavy version everywhere)

- **T0** — no apparatus. A loose note. Most things.
- **T1 (default)** — the **append-only decision log is the core** (non-negotiable for any project making non-obvious choices), plus a one-paragraph profile and a status line. `T1-minimal` collapses all three into a single note.
- **T2 (opt-in module)** — the full engineering framework (TDD, verify-gates, ADRs, prompt-series + executor handoff). Graduate to T2 **only** when work is *delegated to an executor you don't watch* **and** *verified by something other than reading it* (tests / audit / build / reconciliation). Short form: *if you're going to write a verify suite, you've earned T2.*

## First time here?

Open `INSTANTIATION-GUIDE.md` and follow it top to bottom. It assumes you have only this package and an empty vault — no outside knowledge of OM required.

## License

[MIT](LICENSE) — use it, fork it, build on it. Attribution appreciated but the templates are yours to copy into your own vaults freely.

## Origin

Extracted from **Obsidian Mind (OM)**, a personal multi-vault Obsidian system, and generalized into this content-free engine + swappable profile. Versioned via `VERSION` + `CHANGELOG.md`; update an existing vault with `UPDATE-GUIDE.md`.
