---
id: TRC-TPL-SCHEMA                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: schema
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
upstream: "JSON Schema 2020-12 (BSD 3-Clause/AFL 3.0) — see NOTICES.md"
---

# Schema — {{entity}}

> The only primarily machine-readable type. Markdown explains; the JSON
> Schema file in `schemas/` is the contract. Frontmatter mirrors the schema
> so docs and data cannot silently diverge.

## Contract
File: `schemas/{{entity}}.schema.json` · Dialect: JSON Schema 2020-12 (pinned — no draft drift)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://trancendos.example/schemas/{{entity}}/1.0.0",
  "title": "{{Entity}}",
  "type": "object",
  "properties": {
    "id":   { "type": "string", "pattern": "^{{PREFIX}}-[0-9]+$" },
    "{{field}}": { "type": "string", "description": "{{meaning}}" }
  },
  "required": ["id"],
  "additionalProperties": false
}
```

## Field reference
| Field | Type | Required | Meaning / constraints |
|---|---|---|---|
| `id` | string | yes | {{stable, never reused}} |
| `{{field}}` | {{type}} | {{yes/no}} | {{…}} |

## Examples
Valid: `schemas/examples/{{entity}}-valid.json` — {{what it shows}}
Invalid: `schemas/examples/{{entity}}-invalid.json` — fails because {{rule}}

## Versioning and migration
Additive change = minor; breaking = new major + ADR. Migration: {{steps/tool, £0, offline}}
Fingerprint/provenance: {{SHA-256 of canonical form; source of truth location}}
Validator: {{name + pinned version + licence — checked before naming; local/offline only}}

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
