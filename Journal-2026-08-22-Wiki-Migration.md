# Journal, 2026-08-22: J-Lab Wiki migration

**Date:** 2026-08-22

**Status:** observed publication migration; no scientific execution

**Primary source:** Daedalus Wiki repository commit
`e85915e7329b5a9593e7455901a02f8b8055656d`

**Canonical destination:** `docs/wiki/` at J-Lab source commit
`85a3668266be3baea3f4c4eab963d229d7fc3a08`, plus the scoped migration edits
recorded with this entry

## What changed

All 14 Markdown pages in the Daedalus Wiki were enumerated directly from its Wiki
git repository. Every page was already represented under the canonical J-Lab
`docs/wiki/` source tree. Eight destination pages were byte-identical to the
Daedalus versions. Six destination pages intentionally differed because J-Lab
already carried corrections, added provenance, expanded Thoughtseed lineage
coverage, or newer journal navigation. The newer J-Lab versions were preserved
rather than overwritten.

The complete canonical `docs/wiki/` page set was published to the separate
`bionicbutterfly13/jacobian-global-workspace-lab.wiki.git` repository at initial
migration commit `0eb69aa0c0421673773468015748bf0368d2b2cc`. Links that still
targeted the Daedalus Wiki or the historical EvoScientist Pages mirror were
redirected to the J-Lab Wiki.

GitHub initially rejected git publication because the Wiki repository did not
exist until a signed-in user created its first page. Toggling Wiki enablement
through the authenticated GitHub API did not create the repository. After the
first-page gate was satisfied manually, the temporary initialization page was
removed and the complete canonical page set was pushed without retaining a
duplicate source tree.

## What did not change

No experimental protocol, threshold, stimulus, notebook, authorization record,
run artifact, scientific observation, or interpretation changed. The migration
does not elevate any evidence class and does not authorize a model run,
confirmation access, artifact transfer, or publication beyond the Wiki pages.

## Evidence boundary

Scientific inputs, execution gates, and retained artifacts were not accessed or
modified. This was a repository and publication-layer operation only. No
experiment ran.