---
id: TRC-TPL-PROCESS                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: process
diataxis: explanation      # tutorial | how-to | reference | explanation | n/a (record)
owner_seat: "{{Seat ID + JD ref — the Seat owns it, not a named AI}}"
status: draft             # draft | in-review | adopted | superseded | archived
canon_level: draft-for-adoption  # draft-for-adoption | adopted-canon | local-only
version: 0.1.0
created: "{{YYYY-MM-DD}}"
updated: "{{YYYY-MM-DD}}"
supersedes: null          # id of doc this replaces, if any (archive, never delete)
zero_cost: true           # £0 to read/run; name any metering risk in the body
honesty: "implemented/design/prototype/metaphor labelled; quantum/genetic/DNA/cellular/liquidic/fluidic/spatial = classical analogues only"
---

# Process — {{name}}

> How work flows across actors over time. Actors are **Seats**, not named
> AIs. One operator's steps belong in `procedure.md`, linked per stage.

## Purpose and trigger
Purpose: {{outcome}} · Trigger: {{event/schedule/request}} · Owner Seat/JD: {{…}}
Inputs: {{artefacts}} → Outputs: {{artefacts}}

## Flow
```mermaid
flowchart LR
  A[{{trigger}}] --> B[{{stage — Seat}}] --> C{{{gate?}}}
  C -->|approve| D[{{stage}}]
  C -->|reject| E[{{exception path}}]
```
| Stage | Seat (JD ref) | Action | Artefact | Gate/approval |
|---|---|---|---|---|
| {{1}} | {{Seat}} | {{…}} | {{…}} | {{Bot<Agent<AI<Prime<Orchestrator<Human level}} |

## Controls, exceptions, metrics
Controls: {{checks, immutable log, stop rules — delete/merge/payment prompt = cancel + report}}
Exceptions: {{path per failure}} · Metrics: {{measure + target + review cadence}}
Zero-cost: {{metering points + caps/stops}}

## Learning loop
Federated JD learning: {{what feedback reaches the JD; Cornelius controls JD
upgrades; equality cap — no AI outranks another via JD drift.}}

## Quality checklist (delete before adoption, or tick in review)
- [ ] One Diátaxis quadrant only; cross-links instead of mixing tutorial/how-to/reference/explanation
- [ ] Frontmatter complete: id, owner Seat (not a named AI), status, canon level, dates
- [ ] Every `{{placeholder}}` replaced or explicitly marked `TBD — owner + date`
- [ ] Implemented vs design vs prototype vs metaphor labelled; no literal quantum/biological claims
- [ ] Zero-cost stated: what could meter, the cap/stop, paid services excluded ("free tier" names limit + stop-not-bill behaviour)
- [ ] No secrets/values — names only; no personal data beyond what the doc needs
- [ ] Links resolve; diagram source committed (Mermaid/LikeC4), image is a generated view only
- [ ] Accessible: heading order, alt text, light/dark safe, WCAG/ARIA where rendered
- [ ] NOTICES.md attribution present if upstream structure used (see README licence rules)
