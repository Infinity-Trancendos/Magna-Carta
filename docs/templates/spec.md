---
id: TRC-TPL-SPEC                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: spec
diataxis: reference      # tutorial | how-to | reference | explanation | n/a (record)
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

# Spec — {{feature/system}}

> Testable obligation. Intent/place design lives in `location-portfolio.md`;
> decisions in ADRs; proposals needing comment start as RFCs.

## Summary and motivation
{{What + why, 5 lines.}} Non-goals: {{explicitly out of scope}}

## Requirements
Keywords MUST/SHOULD/MAY used in their plain RFC-2119 sense (original wording).
- **REQ-001** {{…}} MUST {{…}} — acceptance: {{test}}
- **REQ-002** {{…}} SHOULD {{…}} — acceptance: {{test}}

## Interfaces and data
API: {{link reference-api/OpenAPI}} · Events: {{AsyncAPI or n/a}} · Data: {{link schema docs}}

## Security, privacy, accessibility
OWASP/GDPR considerations: {{…}} · Data classification: {{…}} · Secrets: names only
WCAG/ARIA + light/dark: {{…}}

## Zero-cost and metering guardrails
£0 proof: {{…}} · Metering points + caps/stops: {{…}} · Excluded paid services: {{…}}
Dependency/licence table: | Name | Pin | Licence | Cost model | Exit route |

## Quality scenarios
{{Stimulus → response → measure, per arc42 §10.}}

## Alternatives and unresolved questions
Alternatives: {{link ADR}} · Unresolved: {{question — owner Seat — date}}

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
