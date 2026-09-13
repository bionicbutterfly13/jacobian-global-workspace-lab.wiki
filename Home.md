# J-space Global Workspace Project

**Principal investigator and J-space exploration: Mani Saint-Victor, MD.**

This Wiki follows the J-space Global Workspace Project in public. Its long-range
question is whether language models contain a small, privileged representational
system that makes selected internal content available for report, control,
reasoning, and flexible use.

The immediate experiment is more modest because the instrument must earn trust
before the theory can use it: can a fitted Jacobian map read target-relevant
information from the correct activation, or does it merely produce
structured-looking output because almost any layer-sized transport would?

The project is deliberately slower than a demo. Every result is separated into:

- **Observed:** directly produced by a recorded run or verified source.
- **Inferred:** a reasoned interpretation that follows from observations.
- **Unknown:** not yet measured or not yet ratified.
- **Authorized:** a human decision permitting a specific bounded action.

That vocabulary is part of the instrument. It prevents a successful program from
being mistaken for a successful experiment.

## Current status

Updated 2026-08-22 from the linked J-Lab journals. The project-state file named
by older Wiki prose is absent from this workspace, so journal-derived status is
attributed rather than presented as a fresh artifact review.

| Layer of work | Current state |
|---|---|
| Scientific claim | Evidence class 1 only; no functional or cognitive claim |
| Stage 1 | Self-consistency established |
| Stage 2 | Ambiguous: non-identity and non-noise, but specificity failed |
| Stage 2b design | Dual-floor, fully crossed 8 donor by 8 broken-map structure ratified |
| Stage 2b implementation | Recovered and CPU/static tested |
| Real model/lens compatibility | Established for the bounded excluded-input T4 smoke |
| 20-prompt pilot | Sensitivity signal positive; required primary result undefined |
| 200-prompt pilot | The Aug. 19 journal records defined positive effects on both floors at all four tested layers; thresholds were not ratified in advance |
| Confirmation preparation | The Aug. 19 sealing journal records frozen thresholds, a sealed 180-prompt set, and execution authorization |
| Confirmation attempt | The Aug. 20 journal records a circular gate that re-derived thresholds from confirmation data; no valid verdict exists |
| Current scientific boundary | Promising pilot evidence class 1; J-space is not yet a confirmed instrument or an IWMT, Thoughtseed, global-workspace, or consciousness result |
| Primary artifact coverage here | Not re-accessed during this Wiki rewrite; status is attributed to the published journals |

The [[Journal 2026-08-19: 200-Prompt Pilot|Journal-2026-08-19-200-Prompt-Pilot]]
records that scaling the pilot to 200 prompts produced defined, positive effects
on both floors at all four tested layers. Because the passing bars were not
ratified before that pilot, the result could inform a later confirmation but
could not confirm itself.

The [[Journal 2026-08-19: Confirmation Sealing|Journal-2026-08-19-Confirmation-Sealing]]
records the later sealing and authorization step. The
[[Journal 2026-08-20: Confirmation Circular Gate|Journal-2026-08-20-Confirmation-Circular-Gate]]
then records that the confirmation notebook re-derived its own thresholds from
the confirmation data. That circular gate invalidated the confirmation path.
A corrected path would require repair, independent review, resealing, and the
corresponding authorization before another run.

## The question in one picture

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
    'primaryColor':'#DCE6F5',
    'primaryTextColor':'#10151C',
    'primaryBorderColor':'#3A4A66',
    'nodeTextColor':'#10151C',
    'textColor':'#10151C',
    'lineColor':'#2563EB',
    'edgeLabelBackground':'#FFFFFF',
    'clusterBkg':'#DCE6F5',
    'clusterBorder':'#3A4A66',
    'fontSize':'15px'
}}}%%
flowchart LR
    A[Correct activation] --> F[Fitted Jacobian map]
    A --> B[Broken map]
    W[Wrong activation] --> F
    W --> B
    F --> D[Decoded target rank]
    B --> D
    D --> Q{Is the fitted advantage larger\nfor the correct activation?}
    Q -->|Yes, with ratified uncertainty| S[Evidence for input-specific transport]
    Q -->|No or unstable| N[No specificity claim]

    classDef box fill:#DCE6F5,stroke:#3A4A66,stroke-width:1.5px,color:#10151C;
    classDef decision fill:#FBE7B2,stroke:#8A6A16,stroke-width:1.5px,color:#10151C;
    classDef good fill:#CDEBD3,stroke:#2E6B3E,stroke-width:1.5px,color:#10151C;
    classDef neutral fill:#E7DDF2,stroke:#5A3E80,stroke-width:1.5px,color:#10151C;

    class A,W,F,B,D box;
    class Q decision;
    class S good;
    class N neutral;
```

A fitted map beating a broken map is not enough. The advantage must be specific
to the correct activation. Otherwise the map may be exploiting geometry without
preserving the information the experiment claims to measure.

## Explore

- [[Concepts and Relationships]]
- [[Global Workspace and J-space]]
- [[Why IWMT Matters]]
- [[Thoughtseeds, IWMT, and the J-space Research Horizon|Thoughtseeds-IWMT-and-the-J-space-Research-Horizon]]
- [[J-space and Thoughtseed Ontology|J-space-and-Thoughtseed-Ontology]]
- [[Stage 2b Experiment]]
- [[Stage 2b Pilot Result]]
- [[Primary Floor Decision]]
- [[Evidence Ledger]]
- [[Runtime Failure Lab Notes]]
- [[EvoScientist Authorship Incident]]
- [[Reproducibility and Gates]]
- [[Wiki Maintenance]]

## Public Wiki

The curated record is published in the
[J-space Global Workspace Wiki](https://github.com/bionicbutterfly13/jacobian-global-workspace-lab/wiki).
Versioned source remains under `docs/wiki/` in the main repository. The former
EvoScientist Pages mirror is historical and is not the authority for this project.

## Repository anchors

This project lives in the canonical `jacobian-global-workspace-lab` repository.
EvoScientist is runtime infrastructure rather than the scientific subject.
Archimedes is the scientific operator; Jacobian Lens is the instrument under
evaluation.

The Wiki is explanatory. These repository files govern the work:

- `.specify/memory/constitution.md`
- `.specify/memory/project-state.md`
- `specs/001-jspace-stage2b/spec.md`
- `specs/001-jspace-stage2b/plan.md`
- `specs/001-jspace-stage2b/tasks.md`
- `specs/001-jspace-stage2b/data-model.md`
- `specs/001-jspace-stage2b/contracts/`
- `docs/research/jspace-hypothesis-ledger.md`
- `docs/research/jspace-thoughtseed-ontology.md`
- `docs/research/jspace-paper-pipeline.md`

When Wiki prose and a governing source disagree, the governing source wins and
the Wiki must be corrected.
