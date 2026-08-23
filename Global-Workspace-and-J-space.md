# Global Workspace and J-space

## The crowded kitchen

Imagine a restaurant kitchen at dinner rush. One cook watches the grill. Another
plates desserts. Someone else counts clean pans. Most of this work stays local.
The pastry cook does not need the temperature of every steak.

Then smoke appears.

That fact cannot remain local. It must reach the cook, the server, the manager,
and perhaps the person reaching for the fire extinguisher. A **global workspace**
is the name for this kind of shared stage: many specialist processes work
quietly, while a small amount of selected information becomes available to many
other processes at once.[1]

The useful question is functional, not mystical:

> What information can the system report, deliberately manipulate, use in
> reasoning, carry into a new task, and withhold from routine processing?

Anthropic reports evidence for a small set of language-model representations
with five such properties: verbal report, directed modulation, internal
reasoning, flexible generalization, and selectivity.[1][2] The authors
call the relevant representational subspace **J-space**.

Those are findings reported by the source paper. The J-Lab does not import them
as validation of its own instrument. It first asks whether its fitted readout is
reliably specific to the internal activation being measured.

They explicitly separate this functional proposal from phenomenal consciousness,
the felt fact that there is something it is like to have an experience.[1] The
J-Lab keeps that separation. A shared computational format is not evidence that a
model feels anything.

## One question moving through a model

Take a simple prompt:

> What color is the planet fourth from the Sun?

The final answer is easy to read: `red`. The interesting part is what happens
before the answer appears. Somewhere inside the model, several pieces must line
up: the ordered planets, the identity of the fourth one, and the color associated
with Mars.

A transformer carries intermediate information in long lists of numbers called
**residual-stream vectors**. A residual stream is the model's evolving communal
scratch space. Each layer reads it, changes it, and hands the result forward.
Those numbers are useful to the model, but they are not written in human words.

The **Jacobian Lens**, or J-lens, asks a precise counterfactual question:

> If this intermediate vector changed slightly, how would later token scores
> change?

The mathematical object that answers that first-order question is a **Jacobian**,
a table of local sensitivities. The source method averages these sensitivities
over prompts, source positions, and destination positions at the same or a later
point in the sequence. Composing the averaged map with the model's final
normalization and vocabulary unembedding estimates effects on present and future
token scores.[1]

In compact form:

```text
intermediate activation at one source position
        ↓
context-averaged Jacobian map
        ↓
model normalization and vocabulary unembedding
        ↓
estimated change in present and future token scores
```

That readout is not a transcript of a hidden sentence. It is a first-order
estimate of which verbal concepts the intermediate state is positioned to affect.
The approximation matters: averaging can erase context, a first-order map can
miss nonlinear effects, and vocabulary words favor what can be named with tokens.

The paper's sparse-frame formalization makes **J-space** more specific than “all
readable activity.” For a chosen sparsity budget `k`, it considers activation
components expressible as non-negative combinations of at most `k` token-indexed
J-lens directions.[1] The choice of `k` is part of the measurement definition,
not a fact discovered without assumptions.

## The mind-reader problem

A machine that always prints a plausible word is easy to admire and hard to
trust. Matrix multiplication will always return numbers. Sorting those numbers
will always return a top-ranked token. Even a bad instrument can look eloquent.

The lab therefore asks a less glamorous question before asking what J-space
means:

> Can we make the lens fail when it ought to fail?

Two traps make that question concrete.

### Trap 1: break the map, preserve its geometry

A **broken map** scrambles the fitted correspondence while preserving important
geometric properties, including the singular-value spectrum. It is not random
noise. It is a counterfeit instrument with the same broad size and strength.

If the fitted and broken maps behave alike, the readable output may come from
generic geometry rather than the learned transport the lens is supposed to
measure.

### Trap 2: give it the wrong activation

A **wrong activation** comes from another prompt. If the fitted map advances the
same target equally well for the correct and wrong activations, then the map may
be imposing its own preferred answer rather than reading the supplied internal
state.

Crossing the two traps produces four cells:

| Activation | Map | What it asks |
|---|---|---|
| Correct | Fitted | Does the intended pair advance the target? |
| Correct | Broken | What survives without fitted correspondence? |
| Wrong | Fitted | Does the fitted map help unrelated content too? |
| Wrong | Broken | What is the matched counterfeit baseline? |

The key quantity is an interaction:

```text
(correct fitted - correct broken)
-
(wrong fitted - wrong broken)
```

A positive fitted-over-broken effect is not enough. The advantage must belong to
the correct activation.

## What the J-Lab record currently says

The chronology matters because the evidence changed.

The July 20-prompt pilot produced a positive result on one sensitivity floor, but
the required primary analysis was undefined because too few arithmetic prompts
survived the preregistered eligibility rule. That result is preserved in
[[Stage 2b Pilot Result]].

The later [[Journal 2026-08-19: 200-Prompt Pilot|Journal-2026-08-19-200-Prompt-Pilot]]
records a 200-prompt GPU pilot with defined positive effects at all four tested
layers on both floors. It also records that the thresholds were not ratified
before that pilot, so the run could propose a confirmation bar but could not
confirm itself.

The confirmation materials were then sealed and authorized, as recorded in
[[Journal 2026-08-19: Confirmation Sealing|Journal-2026-08-19-Confirmation-Sealing]].
The attempted confirmation did not produce a valid verdict. The
[[Journal 2026-08-20: Confirmation Circular Gate|Journal-2026-08-20-Confirmation-Circular-Gate]]
records that the notebook re-derived its thresholds from the confirmation data
instead of applying the frozen values. That is like taking an exam and setting
the passing score after seeing your own result.

These statements are based here on the published J-Lab journal entries. This
rewrite did not independently re-access the retained runtime artifact. The
current boundary is therefore:

- **Recorded observation:** the 200-prompt journal reports broad, positive pilot
  effects on both floors.
- **Recorded failure:** the confirmation journal reports a circular gate that
  invalidated the confirmation path.
- **Unknown:** whether a corrected, separately authorized confirmation would
  clear the frozen bars.
- **Not established:** that J-space is a robust instrument, a world model, a
  biological global workspace, or evidence of consciousness.

## The ladder of claims

```mermaid
flowchart TD
    C[Runtime compatibility] --> I[Input-specific transport]
    I --> R[Reliable J-space measurement]
    R --> W[Workspace-function experiments]
    W --> G[General functional account]
    G -. does not entail .-> P[Phenomenal consciousness]
```

Each arrow needs new evidence. A good result cannot leap over a missing rung.
That discipline is not pessimism. It is how an attractive picture becomes a
scientific instrument.

## The question J-space cannot answer alone

Suppose the lens eventually passes confirmation. We would then have a better way
to observe information that is poised for verbal and flexible use. But a readable
representation is still not necessarily a model of a world.

A world model must keep track of relations: what caused what, what remains when it
is out of view, what an action will change, and which imagined future is worth
pursuing. That harder question is why [[Why IWMT Matters]] comes next.

## Sources

[1] https://transformer-circuits.pub/2026/workspace/index.html
[2] https://www.anthropic.com/research/global-workspace
