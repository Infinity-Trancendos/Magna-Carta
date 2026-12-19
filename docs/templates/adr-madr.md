---
id: TRC-TPL-ADR-MADR                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: adr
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
upstream: "MADR taken under CC0 (dual MIT/CC0) — credit in NOTICES.md"
---

# {{NNNN}}. {{Decision title}}

- Status: {{proposed | accepted | rejected | deprecated | superseded by ADR-NNNN}}
- Date: {{YYYY-MM-DD}} · Deciders: {{Seats/roles; Human where required}}
- Consulted/Informed: {{…}}

> Immutable once accepted: change your mind with a new ADR that supersedes
> this one. Proposals needing comment first use an RFC, then land here.

## Context and problem statement
{{Forces at play, constraints (incl. zero-cost), what happens if we do nothing.}}

## Decision drivers
- {{driver 1}} · {{driver 2}} · {{cost/licence driver}}

## Considered options
1. {{Option A}} 2. {{Option B}} 3. {{Do nothing}}

## Decision outcome
Chosen: **{{option}}**, because {{justification against drivers}}.

### Consequences
Good: {{…}} Bad/trade-offs: {{…}} Cost/licence effect: {{£0 proof or flag}}

### Confirmation
{{How compliance is checked: test, validator, review gate, metric.}}

## Pros and cons of the options
### {{Option A}}
Good: {{…}} Neutral: {{…}} Bad: {{…}}
### {{Option B}}
Good: {{…}} Neutral: {{…}} Bad: {{…}}

## Links
{{RFC, spec, portfolio, superseded ADR, evidence}}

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
