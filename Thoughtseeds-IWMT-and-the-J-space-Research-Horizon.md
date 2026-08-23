# Thoughtseeds, IWMT, and the J-space Research Horizon

## What wins the stage?

Return to the crowded kitchen. The smell of smoke reaches the shared stage because
it matters more than the pastry timer. But the kitchen does not contain only one
candidate for attention. A server is waiting, a pan is burning, a customer has an
allergy, and the manager is asking a question.

Something has to win.

The **Thoughtseed** idea gives us a language for candidate contents that form,
compete, change, and sometimes gain wider influence. The public Thoughtseeds
framework describes thoughtseeds as attentional agents associated with knowledge
domains. Several can be active, while a winner-take-all process allows a dominant
one to enter a global workspace.[6]

That is a theory and a computational framework, not a direct observation of a
brain and not a claim about the hidden contents of a language model. Its value to
the J-Lab is more modest and more testable:

> If several candidate contents compete, can a validated J-space measurement help
> predict which candidate will gain wider computational use?

This page connects three different jobs:

- **IWMT** asks what an integrated, action-guiding world model would require.[3]
- **Thoughtseeds** offer candidate units and competition dynamics.[6]
- **J-space** offers a possible measurement of information poised for report and
  flexible use.[1]

None validates the others.

## A concrete competition

Imagine a model helping someone plan dinner. Three candidate contents become
relevant:

```text
A: use the tomatoes before they spoil
B: the guest has a nut allergy
C: dessert would be pleasant
```

All three can be represented. They should not have equal influence. Candidate B
ought to reorganize the plan because it constrains every later recipe choice.

A Thoughtseed-style description asks:

1. Which candidate is active?
2. Which candidate becomes dominant?
3. What context, goal, or prediction changes the competition?
4. Does the winner persist, disappear, or return?

A J-space experiment asks a different question:

1. Is candidate B measurably present before it is spoken?
2. Does that measured state predict later recipe choices?
3. Does intervening on the state alter several downstream decisions?
4. Do matched non-J-space directions fail to produce the same effect?

The two descriptions meet only if the measurement improves prediction or causal
control under held-out tests. A shared vocabulary word is not enough.

## Keep the Thoughtseed lineages separate

The name “Thoughtseed” currently points to more than one lineage.

### The public Kavi lineage

Kavi, Zamora-López, Friedman, and Patow present a hierarchical framework for
studying thought dynamics in meditation. Their model has three connected levels:
knowledge domains, a Thoughtseed Network in which thoughtseeds compete, and a
meta-cognitive level that regulates awareness.[6] The paper presents a
proof-of-concept simulation of novice and expert Vipassana meditation.[6]

In that framework, a dominant thoughtseed enters the global workspace through a
winner-take-all dynamic.[6] This is useful as an explicit computational proposal.
It is not empirical proof that biological thoughts are literally discrete agents,
that a simulated winner is conscious, or that the same variables exist in a
transformer.

### The separate local software lineage

Earlier J-Lab material also described a local `thoughtseed-runtime` lineage,
attributed there to an unpublished ThoughtSeed hypothesis associated with Ruben
Laukkonen and Shamil Chandaria. That software lineage and the public Kavi
framework must not be merged by name alone.

This rewrite did not directly access the sibling runtime repository, its NOTICE,
or the unpublished manuscript. Therefore it does not repeat detailed
implementation or authorship claims from the older page as newly verified facts.
Before that lineage becomes load-bearing Wiki content, its repository identity,
NOTICE, license, and current interface should be directly re-audited and linked.

This boundary protects both groups. Similar names are not shared provenance.

## The first experiment worth doing

Assume, for the moment, that J-space eventually passes its own confirmation gate.
The first cross-system hypothesis should still be small:

> A preregistered J-space feature improves held-out prediction of candidate
> selection beyond ordinary activation strength, output logits, prompt identity,
> and the candidate system's own selection variables.

The prediction task might look like this:

```text
candidate records + current context
                ↓
baseline model predicts the winner
                ↓
add one preregistered J-space feature
                ↓
does held-out prediction improve?
```

The controls matter more than the impressive diagram:

- **Activation-only:** perhaps stronger activity already explains the winner.
- **Output-logit:** perhaps the final answer already contains all useful
  information.
- **Shuffled J-space:** perhaps any extra feature improves an overfit model.
- **Label permutation:** perhaps the pipeline leaks the answer.
- **Matched non-J-space direction:** perhaps J-space is not special.
- **New prompt family:** perhaps the relationship does not generalize.

If the feature helps only on the examples used to choose it, the hypothesis
fails. If it helps only under one measurement floor, the result is floor
dependent. If a matched direction works just as well, the J-space interpretation
loses its advantage.

## Why the current experiment is not ready

The J-Lab first has to establish that the measuring instrument reads the supplied
activation rather than manufacturing a plausible token.

Stage 2b uses a fitted map, geometry-matched broken maps, correct activations, and
wrong activations. The decisive interaction asks whether fitted correspondence
helps the correct activation more than it helps unrelated content. See
[[Global Workspace and J-space]] for the four-cell design and
[[Stage 2b Experiment]] for the protocol.

The [[Journal 2026-08-19: 200-Prompt Pilot|Journal-2026-08-19-200-Prompt-Pilot]]
records broad positive pilot effects across four layers and two floors. It also
records that the run was a pilot with thresholds not ratified in advance. The
[[Journal 2026-08-20: Confirmation Circular Gate|Journal-2026-08-20-Confirmation-Circular-Gate]]
records that the later confirmation path invalidly re-derived its passing bars
from the confirmation data.

The journals therefore support a narrow status:

```text
promising pilot
      ≠
valid confirmation
      ≠
validated Thoughtseed bridge
```

This page directly reviewed the journals and external source texts. It did not
access the retained pilot artifact, run a model, inspect confirmation data, or
audit the sibling Thoughtseed runtime.

## From a winner to an attractor

Winning once is not the same as persisting.

A candidate may appear briefly, disappear, and return. An **attractor basin** is
a way of describing states toward which a dynamic system tends to return. The
phrase becomes scientifically useful only when it predicts something beyond the
labels used to draw the basin.

A disciplined test would:

1. freeze the basin-building rule;
2. fit it on a training split;
3. predict persistence or re-entry on held-out trajectories;
4. compare against recent rank, activation, prompt identity, and shuffled labels;
5. test a new prompt family.

If the beautiful basin picture adds no held-out predictive power, it was a
picture, not a discovery.

## From prediction error to curiosity

A system can be made to choose the next experiment without pretending it feels
curious. Define curiosity as a visible policy:

> Prefer the affordable experiment whose possible outcomes best separate the
> explanations that are still alive.

That policy can lose. Give it the same budget as random choice, uncertainty-only
choice, novelty-only choice, and coverage-only choice. Measure how many tests it
needs to identify a hidden mechanism and how often it reports a false discovery.

Active inference gives this direction theoretical depth because it treats
information-seeking as part of action selection.[3] But a heuristic inspired by
active inference is not automatically a formal active-inference implementation.
The equations, variables, and decision rule must be shown.

## A world model must survive intervention

The long-range research loop is not “combine everything and see what emerges.” It
is a sequence of questions with exits:

```mermaid
flowchart TD
    L[Primary literature and lab journals] --> H[Bounded hypothesis]
    H --> E[Experiment with a failure rule]
    E --> J[Validated J-space observation]
    J --> T[Candidate competition test]
    T --> P[Held-out prediction]
    P --> C[Causal intervention]
    C --> R[Independent recomputation]
    R --> H
```

At every step the attractive story can be retired:

- J-space may fail confirmation.
- A J-space feature may add nothing to candidate prediction.
- A candidate label may fail to predict persistence.
- An intervention may change words without changing decisions.
- A curiosity policy may lose to random selection.

Those are not embarrassing outcomes. They are the mechanism by which a research
program stops fooling itself.

## What this program does not claim

It does not currently claim:

- that language models are conscious;
- that J-space establishes phenomenal experience;
- that a readable token is an integrated world model;
- that Thoughtseed competition reproduces biological ignition;
- that the Kavi framework and the local software lineage are equivalent;
- that candidate records are literal thoughts;
- that attractor drawings identify natural cognitive states;
- that active-inference-inspired heuristics implement active inference;
- that a software variable named `self` establishes selfhood.

The research horizon is compelling because the pieces might connect. The
scientific program exists because they might not.

## Where to continue

- Start with [[Global Workspace and J-space]] for the candidate instrument.
- Continue with [[Why IWMT Matters]] for the world-model demands.
- Read [[Evidence Ledger]] for claim classification.
- Read [[Reproducibility and Gates]] for execution and publication boundaries.
- Use the linked J-Lab journals for the chronology behind current local claims.

## Sources

[1] https://transformer-circuits.pub/2026/workspace/index.html
[3] https://doi.org/10.3389/frai.2020.00030
[6] https://doi.org/10.3390/e27050459
