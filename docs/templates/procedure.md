---
id: TRC-TPL-PROCEDURE                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: procedure
diataxis: how-to      # tutorial | how-to | reference | explanation | n/a (record)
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

# Procedure — {{task}}

> One operator, one task, safely. If work crosses actors, that's `process.md`.

## Preconditions
- [ ] {{Access/state required}} · Tools: {{pinned versions}} · Cost check: £0 / {{metering + cap}}
- [ ] Backup/snapshot taken: {{where}} · Approval: {{level required + who}}

## Steps
1. {{Exact action/command}} — expected: {{result}} — if not: **STOP**, {{escalate}}
2. {{Exact action}} — expected: {{result}}

## Verification
{{Independent check that it worked + evidence to capture.}}

## Rollback
{{Exact undo steps, in order. Archive, never delete. Tested: {{date/how}}}}

## Evidence log
Append-only record: {{where}} — who (Seat), when, inputs, outputs, fingerprint (SHA-256).

## Stop rules
Stop and report on: unexpected delete/merge/payment prompt, cost/metering
surprise, scope beyond {{boundary}}, or {{task-specific red line}}.
Escalation: {{Seat/JD → Prime → Orchestrator → Human path}}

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
