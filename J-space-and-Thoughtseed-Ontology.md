# J-space and Thoughtseed Ontology

**Status:** inferred research model, not an empirical result
**Governing source:** `docs/research/jspace-thoughtseed-ontology.md`

J-space, transformer layers, Thoughtseed levels, and a global workspace describe
different parts of the proposed system. Treating them as one hierarchy would
make a diagram look simple while hiding what an experiment actually measures.

## Layers, levels, and spaces

| Name | Job |
|---|---|
| Transformer `layer` | The physical model depth at which an activation is measured. Existing J-Lab observations sample Layers 6, 13, 20, and 26. |
| Functional `level` | A level inside an explicitly identified framework. The public Kavi framework distinguishes knowledge domains, a Thoughtseed Network, and metacognitive regulation. |
| J-space | A model-internal subspace identified with the Jacobian Lens. |
| Global-workspace access | A hypothesized transition in which a selected candidate gains measurable influence over later operations. |
| Attractor basin | A frozen label intended to predict persistence, disappearance, or re-entry over time. |

The layer number does not establish a cognitive level. Likewise, global-workspace
access is not assumed to be another geometric space. It must be operationalized
as a downstream effect and tested.

## Thoughtseeds as trajectories

A candidate is indexed by identity, time, transformer layer, and operational
space:

```text
candidate(c, t)
    -> activation summary at layer(l)
    -> sparse J-space readout and frozen alignment feature
    -> competition outcome
    -> later downstream use or non-use
    -> persistence, disappearance, or re-entry at t+1
```

This makes a Thoughtseed a candidate trajectory rather than a point in J-space.
The typed observation keeps three kinds of lineage separate:

- the framework lineage identifies which Thoughtseed theory or neutral
  experimental record is being used;
- the seed ancestry identifies parent and child candidate records;
- the evidence provenance identifies the model, lens, code, stimulus, run, and
  content-addressed artifacts.

The full typed contract is defined in
`docs/research/jspace-thoughtseed-ontology.md`. It retains bounded scores, sparse
readout references, uncertainty, and artifact identities. Raw activations and
full-vocabulary logits remain outside the ordinary observation seam.

## First falsifiable bridge

The first empirical question is narrow:

> Does one preregistered J-space alignment feature improve held-out prediction
> of the winning Thoughtseed after controlling for activation, Hamiltonian
> score, seed ancestry, basin identity, output logits, and prompt identity?

The comparison requires activation-only, Hamiltonian-only, output-logit,
shuffled-J-space, label-permuted, matched non-J-space-direction, and new-prompt-
family controls. Selection and later downstream access are separate outcomes.

The existing `TSDEV-20260821-001` study does not answer this question. It uses a
planted synthetic availability proxy to test transport and analysis plumbing.
Its result cannot validate a real J-space-to-Thoughtseed relationship.

## Boundary

The latest verified Stage 2b confirmation remains `failed` with no scientific
claim. This ontology authorizes no local, Colab, GPU, scientific, or publication
execution. It defines the terms needed to design the next study without turning
an attractive correspondence into evidence.
