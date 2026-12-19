---
id: TRC-TPL-TUTORIAL                # e.g. TRC-DOC-{{slug}}-001 — unique, never reused
title: "{{Title}}"
type: tutorial
diataxis: tutorial      # tutorial | how-to | reference | explanation | n/a (record)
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

# Tutorial: {{first success in plain words}}

> Guided learning: the reader follows exactly and succeeds. No choices, no
> detours, no reference dumps — link out for those. Only write one if a real
> newcomer path exists.

## What you'll build and learn
{{End result + 2–3 things learned.}} Time: {{minutes}} · Cost: £0
You need: {{exact setup, pinned versions; no pipe-to-execute installs}}

## Step 1 — {{action}}
{{Instruction.}} You should see: {{exact expected output/screenshot alt text}}
> Why this works (one line): {{…}} — full explanation: {{link}}

## Step 2 — {{action}}
{{Instruction.}} You should see: {{…}}

## Step N — {{action}}
{{Instruction.}} You should see: {{…}}

## You did it — what's next
Recap: {{what was learned}} · Next tutorial: {{link}} · Now try (how-to): {{link}}
Reference for everything used: {{link}}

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
- [ ] Walked through verbatim by someone who didn't write it; every 'you should see' matched
