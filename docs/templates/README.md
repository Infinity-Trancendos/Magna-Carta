---
id: TRC-TPL-SET-001
title: "Trancendos Canonical Documentation Template Set"
type: template-set-index
diataxis: reference
owner_seat: "SEAT-DOC-001 (DocUtari) via JD-DOC-001"
status: adopted
canon_level: adopted-canon
version: 0.1.0
created: "2026-12-19"
updated: "2026-12-19"
zero_cost: true
honesty: "Adopted by Drew 2026-12-19 (ADR-0001). Canonical home: Infinity-Trancendos/Magna-Carta (package prepared locally; push/PR pending Drew go-ahead). Content licence undecided — all rights reserved by default."
---

# Canonical Documentation Template Set — ADOPTED

> **Status:** Adopted by Drew, 19 Dec 2026, per ADR-0001
> (`../decisions/0001-adopt-canonical-documentation-template-set.md`).
> Owner Seat: SEAT-DOC-001 (DocUtari) via JD-DOC-001 — the Seat owns the
> set; whoever fills it inherits ownership (currently proposed-assignment,
> candidate Fiddius unconfirmed, assigned_ai: null). Canonical home:
> `Infinity-Trancendos/Magna-Carta` — this package is prepared locally;
> landing it needs Drew's push/PR go-ahead. Superseded drafts archived,
> never deleted.

## How to use

1. Copy the one template matching your document's job (table below) into the
   repo/Location. Rename it, fill frontmatter first (`id`, `owner_seat`,
   `status`, `canon_level`), then replace every `{{placeholder}}`.
2. One page, one Diátaxis quadrant. Link across quadrants; don't mix them.
3. Empty sections: write `Not applicable because …` — never stub hollow text.
   Empty quadrants are omitted entirely. A concept-only Location may honestly
   have only README + Location Portfolio + catalog entry.
4. Docs-as-code: Markdown/YAML/JSON in git is canonical. HTML/PDF/images are
   generated views. No hosted portal/renderer/SaaS required to read anything.
5. Owner is a **Seat** (Location holds Seat → Dimensional JD middleware → AI),
   never a named AI hard-coded as staff. Filled-by resolves at render time.
6. Approval order everywhere: Bot < Agent < AI < Prime < Orchestrator < Human.
7. Zero-cost is a hard boundary: state £0 running cost, what could meter
   (Actions minutes, storage, egress, API calls, model tokens), the cap/stop
   in place, and paid services excluded. "Free tier" must name the limit and
   the behaviour at the limit (stop, not bill). No GitHub Actions/Workers/
   Llama recommendations.
8. Honest analogues: quantum/genetic/DNA/cellular/liquidic/fluidic/spatial
   language is design inspiration only — label the classical mechanism
   (annealing-style search, genetic algorithm, hash fingerprint, drift
   simulation, flow pipeline, graph topology) and its status
   (implemented / prototype / planned / metaphor-only).

## Diátaxis quadrants — where a document belongs

| Quadrant | Reader need | Template(s) here |
|---|---|---|
| Tutorial | Learning by doing, guided | `tutorial.md` |
| How-to | Achieving a goal, assumed competence | `how-to.md`, `procedure.md`, `runbook.md` |
| Reference | Looking up facts, dry and complete | `reference-api.md`, `spec.md`, `schema.md`, `repo-readme.md` |
| Explanation | Understanding why, context, trade-offs | `explanation.md`, `location-portfolio.md`, `architecture-arc42-lite.md`, `process.md` |
| Record (n/a) | Decision/identity/history, immutable once accepted | `adr-madr.md`, `seat-jd.md`, `entity-charter.md`, `changelog-release.md` |

Rule of separation: portfolio ≠ spec (intent vs testable obligation);
process ≠ procedure (flow across actors vs one operator's steps);
schema is the only primarily machine-readable type; README is the only
type every repo must have.

## The set (16 templates)

| File | Job |
|---|---|
| `location-portfolio.md` | What a Location is as a place: Pillar, Prime, Seats, navigation, traffic, design |
| `repo-readme.md` | Every repo's front door: what/why/status/run/cost/provenance |
| `architecture-arc42-lite.md` | arc42 12 drawers, trimmed; C4 Context + Container inside |
| `adr-madr.md` | One decision, MADR shape, immutable once accepted |
| `how-to.md` | Goal-oriented guide for a competent reader |
| `tutorial.md` | Guided first success for a newcomer |
| `reference-api.md` | API reference companion to OpenAPI/AsyncAPI + JSON Schema |
| `explanation.md` | Why/context/trade-offs, honest-analogue table |
| `process.md` | Work flowing across actors/Seats over time, gates and metrics |
| `procedure.md` | One operator, numbered safe steps, verification, rollback |
| `spec.md` | Testable requirements (MUST/SHOULD/MAY), interfaces, acceptance |
| `schema.md` | JSON Schema 2020-12 contract + valid/invalid examples |
| `seat-jd.md` | Seat (in Location) → JD (Dimensional middleware) → AI; age tiers |
| `entity-charter.md` | Charter for Entities (no Seat/JD; environmental signals) |
| `runbook.md` | Incident/operations response: detect, triage, fix, escalate |
| `changelog-release.md` | Keep-a-Changelog + release notes, append-only |

Per-repo minimum: `README.md`, `CHANGELOG.md`, `NOTICES.md`, `SECURITY.md`,
`catalog.yaml`, `docs/{index,tutorials,how-to,reference,explanation}`,
`docs/architecture.md`, `docs/decisions/`, `schemas/`, `api/` (only if the
interface exists). Freeze v1 context: 8 Pillars, 44 Locations, 44 Lead AIs,
88 Agents, 176 Bots, 88 Power-Ups — roster facts, not per-Location staffing.

## Licence notes — zero-cost, and the ShareAlike trap

Research snapshot 2026-12-19 (`../templates/RESEARCH.md`, official sources);
not legal advice. Re-verify at adoption and on major version bumps.

| Source | Licence | Adaptation rule for Trancendos |
|---|---|---|
| **arc42** | **CC BY-SA 4.0** (template/structure/explanatory text; your own content written into it stays yours) | ⚠️ **The trap:** internal use unrestricted; *publishing an adapted template* triggers attribution + ShareAlike on that template material. Write guidance in original words, credit in `NOTICES.md`, and if a derived pack is ever published, licence that pack CC BY-SA 4.0 deliberately — don't discover the obligation later |
| **Diátaxis** | **CC BY-SA 4.0** — correction: *not* plain CC-BY; same ShareAlike position as arc42 | Same rule: original wording, attribution, ShareAlike if a derived framework text is distributed |
| **C4 model** | CC BY 4.0 (Simon Brown / c4model.com) | Attribution only; notation/tooling independent — pick Mermaid or LikeC4 (MIT) and stick to it |
| **MADR** | Dual MIT **or** CC0-1.0 | Take under **CC0** to minimise notice friction; still credit in `NOTICES.md` |
| Good Docs Project templates | 0BSD (supporting docs CC BY 4.0) | Copyable base for README/how-to/reference skeletons |
| OpenAPI / AsyncAPI | Apache-2.0 | Pin OpenAPI 3.1.x (JSON Schema 2020-12 alignment) |
| JSON Schema spec | BSD 3-Clause or AFL 3.0 | Pin 2020-12 dialect, declare `$schema`/`$id`; check each tool's licence (some AGPL/proprietary) |
| Rust RFC template | Dual Apache-2.0/MIT | For proposals needing comment before an ADR; IETF RFC style is *not* a free template — conventions only |
| Keep a Changelog | MIT | Convention; discipline is manual |
| Backstage | Apache-2.0 | Borrow `catalog-info.yaml` pattern only; do **not** deploy the portal (hosting/ops cost) |
| BPMN 2.0 / TOGAF / ArchiMate | OMG terms / commercial | Reference vocabulary only / **rejected as canon** — not safely £0 |

Adaptation rules (binding on anyone using this set):
1. No verbatim upstream explanatory text in Trancendos templates; headings/
   structure use is attributed in each repo's `NOTICES.md`.
2. Trancendos's own content licence is a separate, explicit Drew decision —
   templates must not silently imply one. **Open gap:** undecided; public
   repos default to all-rights-reserved for original content meanwhile.
3. Any tool a template names (validator, renderer, generator) needs a
   version-pinned licence + metering check first; "free tier" ≠ zero-cost.

## Adoption record
- [x] Adopted by Drew 2026-12-19 — ADR-0001
- [x] Owner Seat: SEAT-DOC-001 (DocUtari) via JD-DOC-001
- [x] Canonical home: Infinity-Trancendos/Magna-Carta (landing pending push/PR go-ahead)
- [ ] Trancendos content licence — **still Drew's decision** (recommendation L1 all-rights-reserved now, per-repo opt-in later; nothing implied by adoption)
- [ ] Mapping/supersede plan for the 8 drafts + T01–T07 Drive templates (archive, never delete) — Wave 0 item 0.11
- [ ] Validator tooling licence-checked before being named as enforcement — Wave 0 item 0.12
