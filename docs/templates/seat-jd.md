---
id: TRC-TPL-SEAT-JD                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: seat-jd
diataxis: n/a      # tutorial | how-to | reference | explanation | n/a (record)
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

# Seat + Job Description — {{Seat title}}

> Canon model: **Location holds the Seat → JD is Dimensional middleware →
> AI engages from the other end.** Authority lives in the middleware, so
> swapping AIs or JDs under Cornelius never lets one AI outrank another.
> Agents/Bots/Power-Ups nest inside the AI profile, never as Location staff.
> Dimensional's is the cross-cutting staffing dimension over all 44 Locations
> (Queen/HIVE) — not a 45th Location.

## The Seat (in the Location)
- Seat ID: {{SEAT-…}} · Location: {{name + portfolio link}} · Count: {{n}}
- Novelty character (each Seat distinct, designed with love): {{e.g. a barber's
  chair; someone trying to give Slime a letter and it not going well}}
- Age tier: {{AI = adult Seat | Agent = teenage seat (e.g. roller-coaster ride)
  | Bot = children's seat/stool (occasional dog bed)}} — tier must match holder class
- State: {{vacant | proposed-assignment | filled}} — vacancy is honest; never invent a holder
- Approval cap: {{max level this Seat may approve: Bot<Agent<AI<Prime<Orchestrator<Human}}

## The Job Description (Dimensional middleware)
- JD ID: {{JD-…}} · Version: {{x.y.z}} · Owner: {{Cornelius-controlled upgrade path}}
- Purpose: {{one paragraph}} · Responsibilities: {{list}}
- Inputs → Outputs: {{artefacts}} · Tools/MCP permissions: {{allowlist, least privilege}}
- Escalation: {{path + stop rules}} · Conformance tests: {{how JD compliance is proven}}
- Learning rule: federated learning under Cornelius; equality cap — JD drift
  must never let one AI outrank another; upgrades versioned + ADR where material

## The AI (other end of the connection)
- Filled-by: {{AI profile ref — resolved at render time, not hard-coded prose}}
- Tier: {{Prime/AI}} · Agents/Bots/Power-Ups nested in profile: {{link, counts}}
- Capabilities/limits: {{honest, analogue-labelled}} · Seats also held: {{list}}

## Assignment record
Proposed by: {{Seat/date}} · Confirmed by: {{Human/Cornelius gate + date}} ·
Adoption assigns nobody by itself — assignment is a separate gated act.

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
- [ ] Age tier matches holder class; novelty character unique across Seats
- [ ] No holder invented: vacant/proposed/filled stated truthfully
