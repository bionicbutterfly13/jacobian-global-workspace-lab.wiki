# Methods: the confirmation stimulus set

How the sealed 180-prompt Stage 2b confirmation set was generated, and why it is
built the way it is. This is a methods record for the writeup, not a result.

## Why a new set exists

The 200-prompt run did two things that disqualify it from being its own
confirmation. It set and ratified the passing thresholds, and its full results
were inspected prompt by prompt. Grading a test on the same data that set its
passing line, and that the analyst has already seen, measures nothing. The
confirmation must run on prompts the analysis has never touched. So the
confirmation set is new and unseen, generated the same way as the 200-prompt set
but sharing none of its prompts.

## What it is

- 180 prompts, five categories of 36: `antonym_negation`,
  `arithmetic_completion`, `category_membership`, `factual_completion`,
  `multi_token_entity`.
- The same five categories and the same prompt templates as the 200-prompt pilot
  set, so per-category reporting stays comparable across the two.
- Every prompt is written to have a determinate next token under the model's own
  distribution, because the endpoint scores how well a readout ranks that token.
  A prompt with a genuinely open continuation would make the target arbitrary.

## How it was generated

1. **New word banks and a disjoint selector.** `stage2b_confirmation_stimuli.py`
   defines fresh curated candidate banks for each category (new adjectives, nouns,
   facts, and named entities) in the same templates the pilot used
   (`The opposite of X is`, `A X is a kind of`, `Fact: ...`, and so on). The banks
   are deliberately larger than 36 so a deterministic selector can drop any
   collision and still reach 36 per category.
2. **Arithmetic by multiplication.** The pilot arithmetic used addition and
   subtraction frames. The confirmation arithmetic uses multiplication over the
   operands 2 through 7 (`Compute: a * b =`), so no arithmetic prompt can repeat
   a pilot frame while staying small and determinate.
3. **Same manifest machinery.** `build_confirmation_manifest.py` calls the
   pilot's own `stage2b_manifest.build_manifest`, so the confirmation manifest is
   byte-structured identically to the 200-prompt manifest: `s000`-style ids, a
   per-prompt `sha256 = sha256(text.encode("utf-8"))`, and the same canonical
   JSON encoding (`sort_keys=True, indent=2, ensure_ascii=False`, trailing
   newline). Token counts are deliberately not written into the manifest; length
   is measured at preflight against the live tokenizer.
4. **Disjointness is guaranteed by construction and re-checked.** The selector
   filters every candidate against the union of three prior sets the design was
   fitted to or read on: Stage 2's 50 prompts, the 200-prompt pilot, and the
   Stage 1 anchor. The builder then recomputes the confirmation SHA-256 set and
   intersects it with that union, failing closed unless the overlap is zero.
5. **Deterministic.** The banks are fixed and ordered and there is no randomness,
   so rebuilding always produces the identical manifest and the identical digest.

The generator never loads a model, lens, or GPU, and never reads any measurement.

## Verified on 2026-08-19

- 180 prompts, 36 in every category.
- Overlap with Stage 2's 50, the pilot 200, and the Stage 1 anchor: 0 by digest.
- Rebuilding reproduced the identical manifest digest.

## Identities and custody

| Item | Identity |
|---|---|
| Source (pilot 200) manifest SHA-256 | `ba29c629c7b9601980b6c0bb9cd9730242d7cd6b7eacb1166c307837416d4bbf` |
| Confirmation manifest SHA-256 | `9bbbeda654c8b846f8664845885866fd8c416b8e9058bf4ecb5c8cfe2aa59233` |
| Per-prompt digest scheme | `sha256(text.encode("utf-8"))` |
| Manifest canonicalization | `json.dumps(sort_keys=True, indent=2, ensure_ascii=False)` plus trailing newline |

The manifest carries the shared format version string `jspace-stage2b-stimulus/v1`;
the confirmation set is identified by its distinct digest and filename, not by the
version string.

Files:

- `EvoScientist/skills/jspace-research-operations/scripts/stage2b_confirmation_stimuli.py`
- `EvoScientist/skills/jspace-research-operations/scripts/build_confirmation_manifest.py`
- `j-space-lab/jspace-stage2b-confirmation-stimulus-v1.json`

## Notebooks

- Confirmation run vehicle (the sealed 180):
  [`jspace_colab_stage2b_confirmation.ipynb`](https://github.com/bionicbutterfly13/Daedalus/blob/main/j-space-lab/jspace_colab_stage2b_confirmation.ipynb),
  built reproducibly by
  [`build_confirmation_notebook.py`](https://github.com/bionicbutterfly13/Daedalus/blob/main/EvoScientist/skills/jspace-research-operations/scripts/build_confirmation_notebook.py).
- The 200-prompt pilot that set the bar:
  [`jspace_colab_stage2b_full200.ipynb`](https://github.com/bionicbutterfly13/Daedalus/blob/main/runs/jspace-stage2b-full200-upload/jspace_colab_stage2b_full200.ipynb).

The confirmation notebook opens with a guiding cell that links back to this page, the
[Home](https://github.com/bionicbutterfly13/jacobian-global-workspace-lab/wiki/Home)
page, and the
[200-prompt pilot journal](https://github.com/bionicbutterfly13/jacobian-global-workspace-lab/wiki/Journal-2026-08-19-200-Prompt-Pilot).

## Status

- **Authorized:** generation of the sealed set only. Its thresholds were frozen in
  advance (see the ratified-thresholds record). The GPU confirmation run remains
  gated on explicit execution authorization.
- **Sealed:** the set has not been run through the endpoint and its measurements
  do not exist yet. Nothing about the confirmation outcome is known or implied.
- **Blocked (2026-08-20, observed):** an execution attempt on 2026-08-19/20 could
  not produce a valid confirmation. The confirmation notebook re-derives the guard
  and effect thresholds from the confirmation data and grades against them, instead
  of applying the locked bars unchanged as `spec.md:255` and `spec.md:308` require.
  No valid confirmation has run. See
  [[Journal 2026-08-20: Confirmation Circular Gate|Journal-2026-08-20-Confirmation-Circular-Gate]]
  and `specs/001-jspace-stage2b/DEFECT-confirmation-circular-gate.md`.
