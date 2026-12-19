---
id: TRC-TPL-REFERENCE-API                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: reference-api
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
upstream: "OpenAPI/AsyncAPI Apache-2.0; JSON Schema BSD/AFL — see NOTICES.md"
---

# API Reference — {{service/Location}}

> Dry, complete, lookup-shaped. The machine-readable contract is canonical:
> `api/openapi.yaml` (OpenAPI 3.1.x) and/or `api/asyncapi.yaml` (events),
> schemas in `schemas/` (JSON Schema 2020-12). This page is generated from
> them or labelled hand-written with a last-verified date: {{date}}.
> Only document interfaces that exist — never invent an API to fill this in.

## Basics
Base URL / channel: {{…}} · Versioning: {{rule}} · Auth: {{scheme, scopes — names only, no secrets}}
Rate/cost limits: {{limit + stop-not-bill behaviour}} · Errors: {{envelope shape + link schema}}

## Endpoints / operations
### {{METHOD /path}} — {{summary}}
- Purpose: {{one line}} · Permission (Seat/JD + approval cap): {{…}}
- Request: {{params/body — link schema}} · Example: `{{…}}`
- Responses: {{200 shape}} · {{4xx/5xx codes + meaning}}
- Idempotency / side effects: {{…}} · Metering: {{£0 proof}}

## Events (if AsyncAPI)
### {{channel}} — {{event name}}
Payload schema: {{link}} · Ordering/delivery guarantees: {{…}} · Consumers: {{Seats}}

## Data types
{{Link each schema doc; do not redefine shapes in prose.}}

## Deprecations
| Item | Deprecated | Removed | Replacement |
|---|---|---|---|
| {{…}} | {{date}} | {{date}} | {{…}} |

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
