---
id: TRC-TPL-RUNBOOK                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: runbook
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

# Runbook — {{service/Location}}: {{incident class}}

> For the operator at 3 a.m.: detect, triage, fix, escalate. Calm, exact,
> no theory (link explanation). Pair with `procedure.md` for planned work.

## Service snapshot
What it does: {{one line}} · Owner Seat/JD: {{…}} · Dashboards/logs: {{links, £0/local}}
Dependencies: {{…}} · Zero-cost note: {{what must never be scaled into billing}}

## Detection
Symptoms/alerts: {{…}} · Severity guide: {{SEV1…SEV3 definitions + response targets}}

## Triage (first 10 minutes)
1. {{Check}} — healthy looks like {{…}}
2. {{Check}} — if {{symptom}}, go to {{section}}

## Mitigation playbooks
### {{Failure mode A}}
Cause: {{…}} Fix: {{numbered steps / linked procedure}} Verify: {{check}}
Rollback: {{…}} Escalate if: {{threshold}} → {{Seat → Prime → Orchestrator → Human}}

## Comms
Who to tell, when, template: {{…}} · Immutable incident log: {{where}}

## Aftermath
Post-incident review due: {{when}} · Follow-ups → process/JD learning loop: {{link}}
Last game-day / tested: {{date + result — untested runbooks say so}}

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
