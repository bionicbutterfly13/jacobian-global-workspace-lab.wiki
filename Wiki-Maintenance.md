# Wiki Maintenance

This Wiki is a living explanatory layer, not the protocol authority.

## Source of truth

Versioned Wiki source lives under `docs/wiki/` in the main repository. GitHub's
separate Wiki repository mirrors those pages for navigation. Governing protocol,
contracts, tasks, and current state remain under `.specify/` and `specs/`.

The public navigation layer is the
`https://github.com/bionicbutterfly13/jacobian-global-workspace-lab/wiki` Wiki.
The former EvoScientist Pages mirror is historical and is not a protocol or
publication authority for this project.

## Update rule

Every material update should include:

- date;
- status label: observed, inferred, unknown, or authorized;
- direct repository path, run record, hash, or primary external source;
- what changed;
- what did not change;
- whether scientific inputs, gates, or artifacts were touched.

## Writing standard

Explain the mechanism with the smallest concrete example that still preserves the
real structure. Use diagrams where relationships matter. Include exact errors,
but never credentials, tokens, private prompts, or raw evidence artifacts.

Substantive explanatory pages should form a connected narrative rather than a
set of isolated reference sheets. Begin with a concrete puzzle, introduce a
technical term only when the reader needs it, follow one example through the
mechanism, and state where the example or analogy stops matching the real
system. Preserve the actual vocabulary after defining it in ordinary language.

For every external scholarly claim, cite and link the paper at the sentence it
supports, using a DOI, versioned arXiv record, or primary publisher page. For
every local measurement, decision, failure, or authorization claim, link the
exact J-Lab journal entry being used. Attribute journal-derived statements as
journal records unless the primary runtime artifact was directly accessed and
coverage was verified in the current work.

Prefer:

> Torch 2.13 was active while Torchvision 0.26 remained importable. The latter
> attempted to register an operator absent from the active Torch build.

Avoid:

> Colab dependencies were broken.

The first statement can be reproduced and challenged. The second cannot.

## Scientific integrity checks

Before publishing a Wiki update:

1. Compare every numeric claim with its source.
2. Distinguish a local test from a real-runtime observation.
3. Distinguish preparation hashes from authorized hashes.
4. Keep failed attempts in the record.
5. State unknowns explicitly.
6. Do not convert engineering projections into measured runtime.
7. Do not convert evidence class 1 into a functional or cognitive claim.
8. The full stimulus manifest is public, but runtime confirmation access remains
   sealed; do not expose retained evidence artifacts or imply holdout access.

## Page map

- `Home.md`: current orientation and navigation.
- `Concepts-and-Relationships.md`: conceptual model and system relationships.
- `Global-Workspace-and-J-space.md`: theoretical motivation, operational bridge,
  and claim boundaries.
- `J-space-and-Thoughtseed-Ontology.md`: layer, level, space, candidate trajectory,
  and typed-observation distinctions.
- `Stage-2b-Experiment.md`: estimand, controls, floors, and factorial design.
- `Stage-2b-Pilot-Result.md`: observed pilot result and custody boundary.
- `Primary-Floor-Decision.md`: live mechanism alternatives and decision gate.
- `Evidence-Ledger.md`: observations, inferences, and unknowns.
- `Runtime-Failure-Lab-Notes.md`: exact obstacles and repairs.
- `EvoScientist-Authorship-Incident.md`: source-isolation failure, impact, and
  restricted-authorship prevention standard.
- `Reproducibility-and-Gates.md`: source hashes, commands, and authorization chain.
- `Wiki-Maintenance.md`: this policy.

## Review cadence

Update the Wiki after:

- a ratified protocol decision;
- a changed canonical source hash;
- an authorized runtime attempt;
- a new failure boundary;
- a completed independent review;
- a pilot or confirmation decision.

Do not rewrite history when the interpretation changes. Amend the interpretation
and preserve the original observation.
