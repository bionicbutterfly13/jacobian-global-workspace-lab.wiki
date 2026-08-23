# J-space notes, 2026-08-19: the 200-prompt run

Mani Saint-Victor, MD. Working notes on where the J-space work stands after the 200-prompt
run, written so I (or whoever I hand this to) can pick it up cold. Story first, exact
numbers and custody at the bottom.

## What I'm actually chasing

I want to watch an AI model think while it is still thinking, not read its final answer. The
model doesn't leap straight to a reply; it works through roughly 28 layers, where a layer is
one stage of processing, and at each stage it holds a big pile of numbers, called
activations, that stand in for its half-finished thought. The Jacobian Lens is a tool that
reaches into one of those middle stages and turns that pile of numbers into words I can
read. If it works, I get to see reasoning as it happens. That is the whole reason I keep
going.

## The thing that keeps me honest

Here is what I never forget. This lens hands me a clean, confident, sensible-looking readout
no matter what I feed it. It is a fixed multiply-and-add recipe, so it cannot help but
produce something that looks like a thought, even when it read nothing real. It is a fortune
teller who never says "I don't know." So the job is not to admire a smart-looking answer.
The job is to catch the lens lying.

## How I try to catch it lying

I stopped grading the readout and started rigging the inputs so a genuine instrument would
be forced to fail. Two traps. The first I call a broken map: I scramble the lens's own
internal recipe but keep its exact size and shape, the same machine with its wiring
shuffled. If it is really reading the model, this should go blank; if it still prints a
crisp thought, that thought came from the tool, not the model. The second is a donor: I feed
the lens the activations from a completely unrelated prompt, so it has no honest reason to
describe either one clearly.

What I want is a tool that speaks on the real input and falls silent on both traps. The
silence is the evidence. A mind reader I can never catch lying is worthless; one that goes
quiet when there is nothing to read is the real thing.

And I refuse to grade on vibes, so every readout has to beat a floor, a dumb baseline that
just decodes the raw input and skips the middle thinking. If the fancy lens cannot beat that
shortcut, it is adding nothing. I built two floors two different ways and made the lens clear
both, so no single lucky yardstick can flatter me. Hold onto that two-floor idea, it rescues
me later. And every "it beat the floor" is checked by a bootstrap: I reshuffle the prompts
thousands of times to see whether the win survives, which gives a confidence interval, the
range the true number almost certainly sits inside. If the whole range stays above zero
across nearly every reshuffle, it is not luck.

## The road here, mostly near-misses

Stage 1 was the boring check: does the lens agree with itself twice? It did. But a stuck
clock agrees with itself too, and consistent is not the same as informative. It bought me a
starting line, nothing more.

Stage 2, at 50 prompts, gnawed at me. The lens was not identical to the cheap reader and was
not noise, yet it slipped my hardest traps: when I broke the structure, the readout did not
collapse the way an honest instrument should. The fair word was ambiguity, so that is what I
wrote down.

Stage 2b in July was the gut punch. Full design, two floors, every trap, and I could not
even compute my main floor. After the eligibility rules ran, the arithmetic prompts came out
to two usable ones, and my own rule, committed in advance, demanded three. The headline
number did not fail; it simply did not exist. Twenty prompts was too thin, which is what a
rehearsal is for, but it still stung.

On August 16 I ran it at 200 prompts. This time the main floor had 190 usable prompts, the
analysis ran, and the effect came back positive at every layer I checked on both floors,
growing larger the deeper I looked.

## First thing I checked: it is not a few lucky prompts

A tidy average can hide a rotten spread, maybe five standout prompts carrying the whole
thing while the rest do nothing. So I went one prompt at a time. The share with a positive
effect climbs with depth: about 81% at layer 6, 97% at layer 13, and every single one of the
190 prompts at layers 20 and 26. Deep in the model there is nothing left to cherry-pick,
because the effect is in all of them.

## Second thing: the one weak spot is the tool being honest

Early on, at layer 6, two kinds of prompt lagged: negation ("the opposite of hot is ___")
and arithmetic. Either the model has not worked out a negation or a sum that early, so there
is genuinely little to read, which is a fact about the model; or my floor is unfair that
shallow and I manufactured the weakness, which is a fault in my method. Which one it is
matters a lot.

This is where two floors earn their keep. If the weakness were my measurement's fault, it
would show on one floor and not the other, because the two are built from different parts of
the model. Instead it showed on both, nearly dead even: negation came out positive on 58% of
prompts by one floor and 53% by the other. When two rulers that share no construction agree
this closely, they are measuring something real, outside my choice of ruler. So the model
has not done the harder work yet at shallow depth, the lens honestly reports "not much
here," and it lights up once the model has done the work. A tool that stays quiet where
there is nothing and loud where there is something is behaving like a real instrument. That
weak spot is quietly the best news in the run.

## Why I still will not say "confirmed"

All of that is strong, and it is still not proof. The rule that keeps those apart is simple:
you set the passing bar before you look at the scores. Look first, then draw the line, and
you will always draw it where you win, painting the target around the arrow after it lands.
August was a pilot, a rehearsal run whose bar is not locked, and it says so in its own
metadata: thresholds not ratified. So I get to call the result strong and broad. I do not
get to call it confirmed. That word is earned only on a later run whose passing bar was
frozen ahead of time.

## What I do next

Two moves. Use this run to propose an honest passing bar and ratify it in advance, before
any new data exists. Then, only with an explicit go, run one held-out confirmation with that
bar already frozen and grade it against a fixed checklist. Clear that, and only then, the
lens stops being promising and becomes an instrument I can point at the real question: how a
model holds a thought.

---

# The record: exact numbers and custody

## What ran

- one Google Colab GPU run, authorized 2026-08-15 and executed 2026-08-16;
- 200 prompts at layers 6, 13, 20, and 26;
- 64,800 factorized observations, 1,600 prompt-layer records across both floors;
- decoded input-embedding primary floor and decoded layer-0 residual sensitivity floor;
- eight wrong-activation donors crossed with eight broken-map draws, 81 unique readouts
  per locus reconstructing all 64 logical crossings.

The run self-describes as `run_mode: pilot`, `confirmatory_thresholds_ratified: false`,
`scope: open_loop_observation_only`, `evidence_class: direct_runtime_measurement`.

## The July blocker, cleared

In July the primary floor kept only two eligible arithmetic prompts against a minimum of
three, so every primary-floor number was undefined. At 200 prompts the primary floor has
190 eligible prompts, and every interval is defined.

| Floor | Eligible prompts per layer | Status |
|---|---:|---|
| Primary: `input_embedding_decoded` | 190 (arithmetic 30) | Defined at all four layers |
| Sensitivity: `layer0_residual_decoded` | 190 | Defined at all four layers |

Correct effect per layer (99% category-stratified prompt interval):

| Layer | Primary effect, 99% CI | Sensitivity effect, 99% CI |
|---:|---|---|
| 6 | 0.3247 [0.2567, 0.3908] | 0.2925 [0.2357, 0.3552] |
| 13 | 0.6495 [0.5586, 0.7393] | 0.7048 [0.6310, 0.7876] |
| 20 | 1.0760 [0.9732, 1.1764] | 1.1356 [1.0450, 1.2425] |
| 26 | 1.4718 [1.4011, 1.5527] | 1.5315 [1.4459, 1.6255] |

All intervals exclude zero. The signal grows with depth on both floors.

## Prompt by prompt: the effect is broad

Share of the 190 eligible prompts with a positive primary-floor effect:

| Layer | % positive | Median effect |
|---:|---:|---:|
| 6 | 81.1% | 0.156 |
| 13 | 96.8% | 0.596 |
| 20 | 100.0% | 0.981 |
| 26 | 100.0% | 1.090 |

## The weak spot, on both floors

| Category (Layer 6) | Primary `input_embedding` | Sensitivity `layer0_residual` |
|---|---:|---:|
| antonym_negation | 58% | 53% |
| arithmetic_completion | 80% | 85% |
| category_membership | 100% | 100% |
| factual_completion | 82% | 82% |
| multi_token_entity | 85% | 85% |

Both floors show the same Layer-6 weakness, which places the cause in the model, not the
method. It resolves by layer 13 and later (negation 53% to 100%, arithmetic 85% to 100% by
layer 20).

## Where I stand

- **Observed:** GPU execution with pinned model and lens; defined, positive effects on both
  floors at all four layers; broad prompt-level positivity; the shallow weakness on both
  floors.
- **Inferred:** the shallow weakness is model-side, not floor construction; the run
  strengthens the case that a properly frozen confirmation would pass.
- **Unknown:** whether a confirmation with thresholds frozen in advance passes; the ratified
  per-category coverage minimum; the confirmation stimulus-set identity.
- **Authorized:** the 200-prompt pilot only. Confirmation is not authorized. Thresholds are
  not ratified.

This is scientific evidence class 1, pilot-observed. It is not a functional, cognitive,
global-workspace, or consciousness result.

## Custody

| Item | Identity |
|---|---|
| Run id | `b237b8e4-fc28-4d6a-9619-31e12d7546f4` |
| Artifact | `jspace_discrimination_s2b_full200_36d218fca94c32a2.json`, 57.8 MB, 64,800 observations |
| Measurements commit | `653af4f` |
| Authorization record | SHA-256 `45ae77485cfbbf47619b97e67e08afc2e575fa7392ca10259971cffc5c8bd23b` |
| Code bundle | SHA-256 `fab3d69f3f25b1aa3fdb42a99f661b870a7af15d6a1099e39c7f687b4ef5b270` |
| Stimulus manifest (200) | SHA-256 `ba29c629c7b9601980b6c0bb9cd9730242d7cd6b7eacb1166c307837416d4bbf` |
| Target model | `Qwen/Qwen3-1.7B`, revision `70d244cc86ccca08cf5af4e1e306ecf908b1ad5e` |
| Lens | `neuronpedia/jacobian-lens`, revision `a4114d7752d11eb546e6cf372213d7e75526d3a1`, SHA-256 `6fcc79011bd921ffd87612255e2e99950a124fa519470ee44ebaf161c39be9d6` |

Full narrative and per-claim classification: `j-space-lab/JSPACE_RESEARCH_NARRATIVE.md`.
Path to a ratified confirmation: `j-space-lab/GOAL_STAGE2B_CONFIRMATION.md`.
