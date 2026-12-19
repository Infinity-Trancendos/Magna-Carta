---
id: TRC-TPL-LOCATION-PORTFOLIO                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: location-portfolio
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

# Location Portfolio — {{Location name}}

> What this Location is as a place in the ecosystem. Intent, not testable
> obligation (that's `spec.md`). **Names no AI/Agent/Bot as Location staff** —
> Seats live here, JDs are Dimensional middleware, AIs engage from the other end.

## Identity
- Location: {{name}} · Pillar: {{one of 8}} · Prime: {{Prime}}
- Status: {{concept | prototype | deployed | archived}} — evidence: {{link}}
- Repo(s): {{URLs}} · Drive folder: {{path}} · Catalog id: {{catalog.yaml id}}
- Freeze v1 row: {{reference}} · Deviations from Freeze v1: {{none | list + ADR}}

## Purpose and boundaries
{{What this place is for, in plain English.}} In scope: {{…}} Out of scope: {{…}}
Neighbours / dependencies: {{Locations + why}}

## Entry and navigation
- Entry route: Portal → Gates/Lighthouse scanner → through Infinity → {{this Location}}
  (everything goes through Infinity overall; Infinity-One singular account)
- Navigation/depth chain: {{hub → … → here → onward}}
- Traffic streams: users via Light Arc Bridge {{…}}; workers via Nexus {{…}};
  data via HIVE/SWARM {{…}}; merge point: Infinity-Node {{id}}

## Seats held here
| Seat ID | JD ref (Dimensional) | Count | Approval cap | State |
|---|---|---|---|---|
| {{SEAT-…}} | {{JD-…}} | {{n}} | {{Bot<Agent<AI<Prime<Orchestrator<Human cap}} | {{vacant/filled — filled-by resolved at render, not hard-coded}} |

## Modes, Power-Ups and Shards
- Online/offline behaviour: {{…}} · Home/away: {{ultimate spike at home, plain power-up away}}
- Power-Ups / Infinity Shards: {{capability, expiry/revocation, £0 proof}}
- Sub-Locations / Stations: {{list or n/a because…}}

## Visual design
{{Place design in plain English first (Cyber-Royal: royal purple, metallic
gold, dark obsidian — or stated deviation). 2D/3D topology representation,
mini 3D design notes. Approval before CSS/Tailwind.}}

## Interfaces
{{APIs/events/schemas — link `reference-api.md`/`schema.md`; only if they exist.}}

## Honest analogues
| Metaphor used | Classical mechanism | Status |
|---|---|---|
| {{e.g. liquidic flow}} | {{flow pipeline}} | {{implemented/prototype/planned/metaphor-only}} |

## Gaps and provenance
Known gaps: {{…}} · Sources: {{Drive/repo/sheet refs}} · Last verified: {{date + how}}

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
