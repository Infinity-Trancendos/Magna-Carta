---
id: TRC-ADR-DOC-0001
title: "Adopt the canonical documentation template set"
type: adr
diataxis: n/a
owner_seat: "SEAT-DOC-001 (DocUtari) via JD-DOC-001"
status: accepted
canon_level: adopted-canon
version: 1.0.0
created: "2026-12-19"
accepted: "2026-12-19"
updated: "2026-12-19"
supersedes: null
zero_cost: true
honesty: "Accepted by Drew 19 Dec 2026. Package prepared locally for Infinity-Trancendos/Magna-Carta; push/PR landing still needs Drew's go-ahead. Content licence NOT decided by this ADR."
upstream: "MADR taken under CC0 (dual MIT/CC0) — credit in NOTICES.md"
---

# 0001. Adopt the canonical documentation template set

- Status: **accepted** — Drew Porter, 19 December 2026
- Date: 2026-12-19 · Deciders: Drew Porter (Tier 0 Human)
- Consulted/Informed: Cornelius MacIntyre (Orchestrator, JD-upgrade control);
  DocUtari Lead Seat SEAT-DOC-001 (owner, see below)

> Immutable once accepted: change your mind with a new ADR that supersedes
> this one. Draft provenance: `implementation-prep/adoption-adr-draft.md`
> (local workspace), archived with a banner pointing here; never deleted.

## Context and problem statement

The 19 Dec 2026 documentation review found **0 Green / 25 Amber / 23 Red**
across 48 rows (44 Freeze v1 Locations + Foundation/Ecosystem/Network/
Infinity-platform). Green was gated estate-wide: no final Location
Portfolio existed anywhere and no adopted canonical template existed.
Presence across 103 originals: README 74 (71.8%), `docs/` 17 (16.5%),
SECURITY 31, LICENSE 53, none 27. ManagementCenter, AIFactory-Builder
and NetBlocks grade F (no README). Foundation and Network are Red P1.

The merged template set (17 files: index + 16 templates — location-portfolio,
repo-readme, architecture-arc42-lite, adr-madr, how-to, tutorial,
reference-api, explanation, process, procedure, spec, schema, seat-jd,
entity-charter, runbook, changelog-release) merges the earlier 8
canonical-draft templates, with Diátaxis quadrants, arc42-lite headings,
C4 Context+Container, MADR ADRs, owner-Seat frontmatter and quality
checklists.

Constraints: zero cost is a hard boundary; archive, never delete; Seat
model (Location holds Seat → Dimensional JD middleware → AI engages;
Bots children's seats/stools/occasional dog bed, Agents teenage seats,
AIs adult Seats); Entities Seat-exempt with Charters. GitHub consolidation
complete: 352 repos in `Infinity-Trancendos` (org 427, personal 1 collision
`the-book-of-secret-knowledge` — leave it, never delete/recreate).

## Decision outcome

**Adopted by Drew, 19 Dec 2026:**

1. **Template set adopted as-is** (v0.1.0 content, now adopted-canon) as
   the canonical documentation template set.
2. **Canonical home: `Infinity-Trancendos/Magna-Carta`** (existing
   governance/document-framework repo). This package
   (`docs/templates/`, `docs/decisions/`, `docs/seats/`, `NOTICES.md`)
   is prepared locally and lands via branch + PR **only on Drew's
   further push/PR go-ahead** — see `PR-INSTRUCTIONS.md` in the package.
3. **Owner Seat: SEAT-DOC-001 (DocUtari) via JD-DOC-001** — Chief
   Documentation Architecture Officer (Lead Seat, Knowledge Pillar,
   Prime Norman Hawkins). The Seat owns the set; whoever fills it
   inherits ownership. Seat state unchanged by this ADR:
   proposed-assignment, candidate Fiddius unconfirmed, `assigned_ai: null`
   (0 filled estate-wide). No named AI is hard-coded as owner. JD text
   amendment to record template ownership follows Cornelius JD-upgrade
   control (proposed delta in `docs/seats/SEAT-DOC-001-owner.md`).
4. **Content licence: NOT decided.** Adoption implies no licence.
   Recommendation stands: L1 all-rights-reserved now, per-repo opt-in
   later. Drew to rule (liaise point).

### Consequences

Good: one template truth; Portfolios/READMEs written once; Waves 0–6
unblocked; Seat/JD/Entity docs have a stable shape; local validator can
enforce frontmatter/quadrant/Seat pairing.

Trade-offs: owner Seat carries maintenance/versioning duty; 8 earlier
drafts + Drive T01–T07 + 36 draft profiles need mapping/supersede pass
(archive with banners, never delete); publishing an adapted template
pack triggers CC BY-SA obligations (below); templates don't fix content
accuracy.

Cost: £0. Markdown in git, local stdlib validation, no GitHub Actions,
no hosted portal.

### Confirmation

- This ADR accepted by Drew 2026-12-19. ✔
- Template set pinned in Magna-Carta with `NOTICES.md` — package ready,
  landing gated on push/PR go-ahead.
- Local validation passes on the package (see `VALIDATION.md`).
- Quarterly drift report (Wave 6), report-only.

## Licence notes — CC BY-SA Diátaxis/arc42 (the ShareAlike trap)

Research snapshot 2026-12-19, official sources; not legal advice.
arc42 and Diátaxis are **CC BY-SA 4.0**: internal use unrestricted;
publishing an adapted template triggers attribution + ShareAlike on that
template material. Guidance here is original wording, credited in
`NOTICES.md`; if a derived pack is ever published, licence that pack
CC BY-SA 4.0 deliberately. C4 CC BY 4.0; MADR dual MIT/CC0 (taken under
CC0); Good Docs 0BSD; OpenAPI Apache-2.0 (pin 3.1.x); JSON Schema
BSD/AFL (pin 2020-12); Keep a Changelog MIT; Backstage Apache-2.0
(pattern only); TOGAF/ArchiMate rejected as canon. Trancendos's own
content licence is the separate, still-open Drew decision above.

## Links

- Template set: `../templates/README.md`
- Owner Seat: `../seats/SEAT-DOC-001-owner.md`
- Review evidence (local workspace): `documentation-review-complete/`
  SUMMARY, gap-analysis, gap-matrix (48 rows), migration-adoption-plan
  (Waves 0–6), wave0-wave1-checklist
