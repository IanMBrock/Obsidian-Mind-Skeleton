---
title: "{{VAULT_NAME}} — Build Record"
type: reference
created: {{MM-DD-YY}}
archived: false
tags: [build-record, provenance, om-system]
---

# {{VAULT_NAME}} — Build Record

Provenance for this vault's instantiation: which skeleton version built it, the decisions made, and a frame of reference for later updates and for adding capabilities the vault doesn't have yet (e.g. becoming a home-station or satellite). This is a **frozen record** — append a new dated entry when you re-instantiate or apply a skeleton update; don't rewrite history.

**Built from skeleton version:** {{X.Y}}
**Built on:** {{MM-DD-YY}}
**Canonical package (logical pointer):** {{where the current skeleton lives — e.g. `OM System Skeleton/` on the synced drive, or the source archive}}

## Profile decisions at build time
- **Reporting role:** {{standalone | home-station | satellite}}
- **Subsystems on:** {{daily brief? security threat-scan? schedulers?}}
- **Cohort:** {{none | the agent roster}}
- **Domains seeded:** {{...}}
- **Notable choices / things inferred:** {{anything customized or guessed}}

## Latent capabilities (not built — available later)
- {{e.g. "Satellite reporting — to enable: set reporting.role: satellite, write _Status/<vault>.md, push a copy to the home's _Status/. See CROSS-MACHINE §5b in the CURRENT package."}}
- {{e.g. "T2 engineering module — attach to a project that becomes delegated-and-verified."}}

## Update history
- {{MM-DD-YY}} — instantiated from v{{X.Y}}.
- (future) {{MM-DD-YY}} — updated v{{A.B}} → v{{C.D}}; applied CHANGELOG deltas: {{one-line summary}}.
