---
title: "T2 Engineering Module — by-reference manifest"
type: reference
created: 06-09-26
tags: [om-system-export, skeleton, module, t2, engineering, by-reference]
---

# T2 Engineering Module (opt-in, heavy methodology)

The full engineering discipline for projects that have earned it. **This module is a manifest, not a library.** It points at canonical sources by **root-relative logical path** and is **never a copy of them.** Copying manufactures duplication-drift — the exact failure this whole system is designed to avoid (a 0-byte stub of a copied framework is what first surfaced it).

## When to attach this module

Attach to a project **only** when both are true:
1. **Distrusted executor** — the work is delegated to something you don't watch (an agent, a build, a pipeline), so the vault is the only thing keeping intent from drifting.
2. **Hidden failure** — it can be "done" and silently wrong (compiles/ships/corrupts) and you can't catch that by reading; you need verification.

Short form: **if you're going to write a verify suite, you've earned T2.** Otherwise stay at T1 (profile + decision log + status). "Is it code?" is *not* the test — agent-drafted prose you'll read fully stays T1; a delegated-and-verified non-code task can rise to T2.

## What the module provides (by reference)

Fill `{{FRAMEWORK_VAULT}}` with the logical root of the vault that canonically owns the framework (e.g. `CodeVault`). Resolve these against the synced copy on the local machine — **do not** transcribe their contents here.

- **Programming Practices Framework** → `{{FRAMEWORK_VAULT}}:Best Practices/Frameworks/Programming Practices Framework--<MM-DD-YY>--<author>.md`
- **Pitfalls catalog** → `{{FRAMEWORK_VAULT}}:Best Practices/Pitfalls.md`
- **Prompt-Series convention** (executor handoff discipline) → `{{FRAMEWORK_VAULT}}:Best Practices/Workflows/Prompt Series Convention--<MM-DD-YY>--<author>.md`
- **Design systems / verify-gate patterns** → `{{FRAMEWORK_VAULT}}:Best Practices/Frameworks/Design Systems/`

## How a T2 project uses it

1. The project's **profile** sets `tier: T2` and lists which module sources apply.
2. The project keeps its own T1 core (profile + decision log + status) **plus** the T2 artifacts the framework calls for (ADRs, test plan, prompt series, §-audits).
3. References to the framework are written logically (`{{FRAMEWORK_VAULT}}:…`), so they resolve on every machine that syncs that vault, regardless of where it's mounted.
4. If the framework vault doesn't sync to this machine, the project records that gap rather than copying the framework in.

## The one hard rule

> **Import by reference. Never by copy. Never an absolute drive path.**
> The framework has exactly one canonical home. This module borrows it; it does not clone it.
