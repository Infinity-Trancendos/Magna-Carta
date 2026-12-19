---
id: TRC-TPL-EXPLANATION                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: explanation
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

# {{Concept}} — explanation

> Understanding, not instructions. No steps here (link how-to/procedure),
> no lookup tables (link reference). Say why, and what was traded away.

## The idea in one paragraph
{{Plain-English summary a newcomer could repeat back.}}

## Context and history
{{Where this came from, what problem forced it, prior art. Dated evidence.}}

## How it fits the ecosystem
Foundation (Parent) → Trancendos (Ecosystem) → Infinity (Network) → Pillars
→ Locations: {{where this sits}} · Neighbours: {{…}}

## Trade-offs and alternatives
Chosen: {{…}} because {{…}}. Rejected: {{…}} because {{…}} (link ADR).
Costs: £0 because {{…}}; what would break the zero-cost rule: {{…}}

## Honest analogues
| Metaphor | Classical mechanism actually used | Status |
|---|---|---|
| {{quantum/genetic/DNA/cellular/liquidic/fluidic/spatial term}} | {{annealing/GA/hash/drift/pipeline/graph}} | {{implemented/prototype/planned/metaphor-only}} |

## Open questions
{{Unresolved, with owner Seat + date — not buried.}}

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
