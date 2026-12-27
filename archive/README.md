# ZAMICORE Historical Archive

This directory contains historical ZAMICORE specifications and source artifacts restored from earlier Git objects.

## Scope and status

- These files are archival records, not a current supported implementation.
- Their restoration preserves historical content; it does not assert that the code compiles, runs, or implements every accompanying design claim.
- Original Git objects remain available through their source commits and blob identities.
- Normalized archive filenames are used where the original names were ambiguous or lacked an extension. File contents are copied unchanged from the recorded Git blobs.
- Historical revisions of the stratum format and evolving specifications are kept separately rather than silently replacing one another.

## Contents

- `specifications/early/` — early state-vector and evolving architecture drafts.
- `specifications/master-architecture-v1/` — integrated Master Architecture v1.0, including the historical Q1–Q4 memory model.
- `specifications/v2.3/` — initial and updated waveguide v2.3 specification snapshots, plus drift-related supplements.
- `specifications/expanded/` — includes the separate early cognitive-OS overview; it is not the waveguide v2.3 master text.
- `specifications/early/` — includes two snapshots of the evolving `SPEC_DRAFT.md`.
- `specifications/expanded/` — later expanded architecture documents and summaries.
- `source/include/` — historical C interface and format artifacts.
- `source/io/`, `source/math/`, `source/verification/` — historical source files.
- `source/profile-artifacts/` — historical profile-format artifact.

## Important distinctions

1. The Q1–Q4 memory model belongs to the historical ZAMICORE architecture. It is not Mind Square.
2. Mind Square remains a separate research note in `research/mind-square`; its intentionally abstract description is unchanged.
3. RRE is a separate experimental research line. Its Python implementation has not been confirmed in this repository; this archive does not claim to restore it.
4. Historical architecture proposals and numerical claims should be treated as hypotheses or design specifications unless independently validated.

For file-level provenance, see [the source register](../docs/history/SOURCE_REGISTER.md). For the reconstructed development sequence, see [the repository inventory](../docs/history/REPOSITORY_INVENTORY.md).
