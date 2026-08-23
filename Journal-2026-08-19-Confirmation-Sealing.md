# Journal, 2026-08-19: sealing the confirmation run

Backfilled record (written 2026-08-20) of preparing and sealing the Stage 2b 180-prompt
confirmation run: the code bundle, the notebook, the ratified thresholds, and the signed
authorization. This entry documents the sealing milestone; the run attempt and its outcome
are in the 2026-08-20 entry.

**Date**: 2026-08-19 (authorization signed 2026-08-19T17:52:25Z)
**Status**: authorized (thresholds ratified; execution authorized) — recorded after the fact
**Primary sources**: `runs/jspace-stage2b-confirmation-upload/` (notebook, code bundle, stimulus set, authorization record); commits `f7cf55c`, `24b3d90`, `358c997`, `3055177`
**What changed**: the confirmation set, notebook, and code bundle were sealed and content-addressed; thresholds were ratified and an execution authorization was signed
**What did not change**: the 200-prompt pilot measurements; the frozen threshold values (derived from the pilot)
**Scientific inputs / gates / artifacts touched**: thresholds ratified (`THRESHOLDS_RATIFIED: true`) and confirmation execution authorized in the authorization record; no GPU run had yet occurred

## What was sealed

The confirmation runs the whole sealed 180-prompt set, balanced 36 per category across five
categories (antonym_negation, arithmetic_completion, category_membership, factual_completion,
multi_token_entity). The authorization freezes the pass/fail bars derived from the 200-prompt
pilot: the denominator guard `NTA_MIN_DENOMINATOR = 0.3388633415411974`, the four-layer
`SPEC_MIN_EFFECT` (one half of the pilot primary-floor effect means), and the four-layer
`INTERACTION_MIN_EFFECT`. The authorization instruction, recorded and hashed, was: "Authorize
the sealed Stage 2b 180-prompt confirmation run on Colab, graded against the pre-frozen
thresholds."

## Initial sealed identities (SHA-256, as first authorized)

| Source | SHA-256 |
|---|---|
| Confirmation set (180 prompts) | `9bbbeda654c8b846f8664845885866fd8c416b8e9058bf4ecb5c8cfe2aa59233` |
| Code bundle | `753583481da575842fc48561c645166cf79b5924961760ac06e86d23b1634f6b` |
| Notebook | `6e2241379707e768f13aa59628f6502d3fc4af13938f72aa4d98a471d84e0f42` |
| Authorization record | `924bc7a2b66e1fa4d4ffb3bbf45bafb3663dda808a5130195b062a2d8fd3a793` |

These identities changed the next day during the run attempt when two integrity problems in
the bundle and notebook were repaired. The lineage of those changes is recorded in the
[2026-08-20 entry](Journal-2026-08-20-Confirmation-Circular-Gate).

## Why "authorized" is not "confirmed"

Sealing and authorizing the run is a separate gate from a valid confirmation result. At the
close of 2026-08-19 nothing about the confirmation outcome was known or implied; the set had
not been run through the endpoint. The 2026-08-20 attempt then revealed that the sealed
notebook could not produce a valid confirmation regardless (see that entry).
