---
id: TRC-TPL-ARCH-ARC42-LITE                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: architecture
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
upstream: "arc42 structure CC BY-SA 4.0 + C4 CC BY 4.0 — original wording, see NOTICES.md"
---

# Architecture (arc42-lite) — {{Location/repo}}

> All 12 arc42 headings kept so nothing has nowhere to go; one-line
> "not applicable because…" is honest, hollow filler is not. Mandatory
> substance: §1, §2, §3, §5, §7, §9, §11, §12. Guidance here is original
> wording — do not paste arc42/Diátaxis explanatory text (CC BY-SA).

## 1. Introduction and goals
{{Purpose, top quality goals (ranked), stakeholders (Seats, not named AIs).}}

## 2. Constraints
Technical/organisational: {{…}} **Zero-cost constraint:** £0; metering risks
{{…}}; caps/stops {{…}}; excluded paid services {{…}}.

## 3. Context and scope
C4 System Context diagram (source committed): {{Mermaid/LikeC4}}
Infinity entry route, neighbouring Locations, external systems: {{…}}

## 4. Solution strategy
{{Key decisions/patterns in 5 lines; link ADRs.}}

## 5. Building block view
C4 Container diagram: {{…}} Components only where they earn their keep: {{…}}
Location Portfolio → Seats → JDs → AIs mapping: {{link portfolio + seat-jd docs}}

## 6. Runtime view
{{Key scenarios/sequences; traffic streams — users Light Arc Bridge, workers
Nexus, data HIVE/SWARM, merging at Infinity-Nodes.}}

## 7. Deployment view
{{Online/offline modes, home/away Shard behaviour, self-hosted/local-first
topology, exit route from every hosted dependency.}}

## 8. Cross-cutting concepts
{{Security (OWASP/GDPR), accessibility (WCAG/ARIA, light/dark), logging
(immutable), honest-analogue labelling, policy inheritance by reference.}}

## 9. Architecture decisions
Link `docs/decisions/` ADRs — do not duplicate their text here. {{index link}}

## 10. Quality requirements
{{Quality tree + concrete scenarios: stimulus → response → measure.}}

## 11. Risks and technical debt
{{Risks, debt, known failures — stated plainly with evidence dates.}}

## 12. Glossary
Ecosystem glossary is source: {{link}} · Local additions only: {{term — meaning}}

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
