---
id: TRC-TPL-CHANGELOG-RELEASE                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: changelog-release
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
upstream: "Keep a Changelog convention (MIT) — see NOTICES.md"
---

# Changelog — {{repo/Location}}

> Append-only, human-first, newest first. Versions follow SemVer; dates ISO.
> Never rewrite history — correct with a new entry. Release notes below the
> changelog entry expand the same facts for readers; they don't replace it.

## [Unreleased]
### Added
- {{…}}
### Changed
- {{…}}
### Deprecated / Removed / Fixed / Security
- {{…}}

## [{{x.y.z}}] — {{YYYY-MM-DD}}
### Added
- {{feature}} ({{spec/ADR link}})
### Fixed
- {{fix}} — evidence: {{test/link}}

---
# Release notes template — {{name}} {{x.y.z}} ({{YYYY-MM-DD}})

## Highlights
{{3 bullets a non-specialist understands. Honest status: shipped vs prototype.}}

## What changed
{{Grouped Added/Changed/Fixed/Security, linking changelog + ADRs.}}

## Upgrade / migration
{{Steps or "none". Breaking changes called out first. Rollback: {{…}}}}

## Cost and licence
£0 impact: {{metering changes or none}} · New dependencies: {{name/pin/licence/exit}}
Known issues: {{stated plainly, with workarounds or "none known" + date}}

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
