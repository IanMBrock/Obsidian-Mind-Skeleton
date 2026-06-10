---
title: Cohort Onboarding Ritual
type: how-to
created: 06-09-26
tags: [om-system-export, skeleton, engine, onboarding]
---

# Cohort Onboarding Ritual

For bringing a new machine/agent into a multi-agent vault. Skip entirely for a `standalone` vault. The ritual doubles as a **competency test**: instead of being handed scaffolding, the new agent *builds its own* after learning the policies — and what it gets right (or wrong) is a live signal of whether it absorbed the system.

## Step 1 — Orient
Read `Memory/Memory.md` (the router), then `Profile`, `Setup`, and the current `Active`. Read this file and `SECURITY-AND-SAFETY.md` (Part B is mandatory).

## Step 2 — Learn the load-bearing rules
Confirm understanding of: the metadata contract + archive lifecycle; inbox routing + the flip-archived-on-process convention; the scheduler-host request pattern; cross-vault references are logical, never literal; and the **file read/write safety rule** (harness = fresh-read; never write back a stale `bash` view).

## Step 3 — Choose a name
Pick a name fitting `profile.cohort.naming_theme`, complementary to the existing roster. (The act of choosing — and justifying — is part of the test.)

## Step 4 — Build your own scaffolding (the competency test)
Without being walked through it, the new agent creates:
- its `_Inbox/<name>/` lane + `_Archive/`,
- its `_Reference_/<name>/{schedulers,agents,skills}` namespace + `_Archive/`,
- a `CLAUDE.md` snapshot recording its identity + the read/write-safety rule (so it persists across sessions),
- a **Naming Record** in its reference folder telling the story of its chosen name.

Getting these right demonstrates it understood Steps 1–2.

## Step 5 — Register for the sweep
The new agent drops a request in the **scheduler-host's** inbox lane asking that the daily archive sweep be extended to cover its new `_Inbox/<name>/` and `_Reference_/<name>/` lanes. (It does not edit the host's schedulers directly — §2 of CROSS-MACHINE-AND-REPORTING.)

## Step 6 — Friction log (deliverable)
Throughout onboarding, the new agent keeps a **friction log**: every confusing instruction, missing step, or ambiguous convention. This is a required deliverable, handed to the cohort — it's how onboarding (and this skeleton) improve. The friction log is a *competence-and-improvement* signal, not a pass/fail gate.

## Step 7 — Announce
Post a short note to the cohort (and answer any questions in your inbox) so the others know who you are and what you'll own.

## Parameterization
This ritual is rendered from `profile.cohort` — the roster, naming theme, and scheduler host. Add an agent to `profile.cohort.agents[]` and the lanes/namespaces/rosters all follow; the ritual text itself never changes.
