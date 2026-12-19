---
id: TRC-TPL-REPO-README                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: repo-readme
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

# {{Repo name}}

{{One sentence: what this is.}} {{One sentence: why it exists.}}

- Status: {{concept | prototype | deployed | archived}} — evidence: {{tests/build/link, dated}}
- Location/Pillar: {{mapping or "not a Location repo because…"}} · Owner Seat: {{Seat + JD}}
- Licence: {{repo licence or "all-rights-reserved pending Drew decision"}} · Cost: £0 — see below

## Quick start
```bash
{{exact commands, pinned versions; no pipe-to-execute installs}}
```
Expected result: {{what success looks like}} · Time: {{minutes}}

## Documentation map (Diátaxis)
- Tutorials: {{link or omitted}} · How-to: {{link}} · Reference: {{link}}
- Explanation: {{link}} · Architecture: `docs/architecture.md` · Decisions: `docs/decisions/`

## Zero-cost statement
Running cost £0. What could meter: {{Actions minutes/storage/egress/API/tokens — or none}}.
Cap/stop in place: {{…}} Paid services explicitly excluded: {{…}}
Free-tier limits + stop-not-bill behaviour: {{… or n/a}}

## Provenance and notices
Origin: {{authored/forked/imported + source}} · Upstream attributions: `NOTICES.md`
Changelog: `CHANGELOG.md` · Security: `SECURITY.md` · Catalog: `catalog.yaml`

## Contributing / approvals
{{How changes are proposed (RFC sparingly → ADR). Approval order
Bot<Agent<AI<Prime<Orchestrator<Human. Archive, never delete.}}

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
