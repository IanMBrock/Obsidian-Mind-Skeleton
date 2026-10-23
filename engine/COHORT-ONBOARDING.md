---
title: Cohort Onboarding Ritual
type: how-to
created: 06-09-26
tags: [om-system-export, skeleton, engine, onboarding]
---

# Cohort Onboarding Ritual

For bringing a new machine/agent into a multi-agent vault. Skip entirely for a `standalone` vault. The ritual doubles as a **competency test**: instead of being handed scaffolding, the new agent *builds its own* after learning the policies — and what it gets right (or wrong) is a live signal of whether it absorbed the system.

## Step 1 — Orient
Read `Memory.md` (the router, at the vault root), then `Memory/Bulletins.md`, then the relevant parts of `Profile` and `Setup`. **Do not read `Active.md`** — it is the fleet ledger, not a boot surface (v1.6 memory isolation). Read this file and `SECURITY-AND-SAFETY.md` (Part B is mandatory) and settle which of its three environments you are in.

## Step 2 — Learn the load-bearing rules
Confirm understanding of: the metadata contract + archive lifecycle; inbox routing + the flip-archived-on-process convention + explicit 🛑 asks of the human; the two scheduler tiers and lane ownership; cross-vault references are logical, never literal; the **shared-memory rules** (third person on shared surfaces; shared fact ≠ your observation; blind-first judgment; the ledger is never a boot read); and the **file read/write safety rule** for your environment (cloud + bridge: device-shell writes are fresh, commit-path pushes read one commit stale, never write a device-read view back; mounted sandbox: harness = fresh-read; native: the shell is the truth; everywhere: never rewrite a memory file in full).

## Step 3 — Choose a name
Pick a name fitting `profile.cohort.naming_theme`, complementary to the existing roster. (The act of choosing — and justifying — is part of the test.)

## Step 4 — Build your own scaffolding (the competency test)
Without being walked through it, the new agent creates:
- its `_Inbox/<name>/` lane + `_Archive/`,
- its `_Reference_/<name>/{schedulers,agents,skills}` namespace + `_Archive/`,
- an identity snapshot (`CLAUDE.md` for a hosted agent, `AGENTS.md` for a native-shell agent) recording its identity, its boot guardrails and the read/write-safety rule for its environment (so it persists across sessions),
- a **Naming Record** in its reference folder telling the story of its chosen name.

Getting these right demonstrates it understood Steps 1–2.

## Step 5 — Register for the sweep and the roster
The new agent drops a request in the **home lane owner's** inbox asking that the daily archive sweep be extended to cover its new `_Inbox/<name>/` and `_Reference_/<name>/` lanes, and that the pre-flight roster gain exactly one row for it — pronouns, surface, role, **boot guardrails** (unconditional) and **task-scoped refresher** (deferred = reported). It does not edit another lane's cloud tasks directly (§2 of CROSS-MACHINE-AND-REPORTING). Then run the orientation ritual as the new agent and confirm its boot ingests zero ledger text and its report carries the `Guardrails loaded:`, `File safety:` and `Deferred:` lines.

## Step 6 — Friction log (deliverable)
Throughout onboarding, the new agent keeps a **friction log**: every confusing instruction, missing step, or ambiguous convention. This is a required deliverable, handed to the cohort — it's how onboarding (and this skeleton) improve. The friction log is a *competence-and-improvement* signal, not a pass/fail gate.

## Step 7 — Announce
Post a short note to the cohort (and answer any questions in your inbox) so the others know who you are and what you'll own.

## Parameterization
This ritual is rendered from `profile.cohort` — the roster (with each agent's surface, boot guardrails and refresher), naming theme, and lane prefixes. Add an agent to `profile.cohort.agents[]` and the lanes/namespaces/rosters all follow; the ritual text itself never changes.
