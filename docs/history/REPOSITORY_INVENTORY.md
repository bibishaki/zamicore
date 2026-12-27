# ZAMICORE Repository History and Classification

**Status:** working inventory; not a declaration that every historical design was implemented or validated.  
**Prepared from:** Git history and file trees available in this repository.  
**Working branch:** `maintenance/repository-organization`.  
**Scope:** repository organization only. This document does not modify the scientific content of historical specifications.

## 1. Purpose

This inventory separates the research lines that accumulated in the repository, records where their source material appeared, and proposes a coherent archival structure. Historical files are preserved in Git history. Their removal from a later tree did not erase their Git objects.

The current public `main` branch is intentionally left unchanged during this inventory phase.

## 2. Reconstructed development sequence

### 2.1 Initial repository state

- Initial commit: [792753f3](https://github.com/bibishaki/zamicore/commit/792753f3d7a522c80d8c0171b833d49d9a573b86).
- The initial tree contained only `README.md` and `LICENSE`.
- This is the repository starting point, not yet a substantive technical architecture.

### 2.2 Early state-vector and inference specifications

- [SPEC.md creation](https://github.com/bibishaki/zamicore/commit/30965f24a2973d015da4b98a9d7b1ec5a013e71e) introduced an early system specification covering state-vector anchoring, storage, vector operations, tensor injection, layer cut-off, and two-phase inference.
- [SPEC_DRAFT.md creation](https://github.com/bibishaki/zamicore/commit/f305a8ebcfdf35a14cd3c6ba0f32a4fadb84fc64) began a much larger evolving design. Its later historical snapshot contains sections on latent-space navigation, two-stage inference, 4 KB strata, SIMD, memory graphs, semantic barycenters, orchestration, consolidation, and the four-quadrant memory model.
- [ARCHITECTURE_DRAFT.md](https://github.com/bibishaki/zamicore/commit/9048ea6ad8) and [ARCHITECTURE_SUMMARY.md](https://github.com/bibishaki/zamicore/commit/48864eede6) are supporting architecture drafts/summaries, not independent implementations.

**Classification:** historical ZAMICORE architecture and inference concepts. Treat the mathematical and hardware claims as design proposals unless separately supported by implementation and test evidence.

### 2.3 ZAMICORE v1.0 integrated architecture

- [Master Architecture Specification v1.0](https://github.com/bibishaki/zamicore/commit/bd4368ebd92d8e797ca2d9c8f61bd3693735e69d) consolidated the evolving ideas into four levels: storage/hardware, waveguide/inference, semantic ontology, and orchestration/autonomy.
- It explicitly includes the **four-quadrant ZAMICORE memory model**:
  - Q1 — system ontology/core;
  - Q2 — user profile;
  - Q3 — working scratchpad;
  - Q4 — current session stream.
- This is a historical memory-classification model. It is **not** the later research concept named Mind Square and must not be renamed or merged with it.

**Classification:** integrated architectural specification, with the Q1–Q4 memory model retained as a distinct historical subtopic.

### 2.4 Waveguide, drift, frame-buffer and storage experiments

The historical tree immediately before the September 9 cleanup contained:

- `SPEC_v2.3/v2.3.1` and `SPEC_v2.3/v.2.3.2`;
- `The physical and matical_model_Drift Zone`;
- `ZAMICORE Specification`;
- `include/ARCHITECTURE_DRAFT.md` and `include/ARCHITECTURE_SUMMARY.md`;
- `include/zami_frame_buffer.h`, `zami_frame.h`, `zami_code_mode.h`, `zami_storage_layout.h`, `zami_profile.bin`;
- `include/zamicore_barycenter.h`, `zamicore_io.c`, `zamicore_math.c`, `zamicore_stratum.h`, and `zamicore_waveguide.h`.

Relevant history:
- [v2.3 master specification](https://github.com/bibishaki/zamicore/commit/6a03145156cdab51886d656f8c366111ecc22bd1);
- [v2.3 storage/I/O expansion](https://github.com/bibishaki/zamicore/commit/4a643ffcb7035d33df6e623002feb6652dff632f);
- [drift-zone and waveguide-related additions](https://github.com/bibishaki/zamicore/commit/483d854c95840b5ff02b5a8420760617afd88357) and [frame-buffer work](https://github.com/bibishaki/zamicore/commit/a912e99720935de6802dac9d2c9a0b8ccecde82a).

**Classification:** one historical ZAMICORE technical line, best separated into:
1. waveguide and inference model;
2. drift-zone and state-control model;
3. frame-buffer and execution interface;
4. stratum, storage and I/O format;
5. semantic/vector primitives.

The C files and headers are historical source artifacts. Their presence in Git does not by itself establish a complete, buildable or validated implementation. Build and runtime status remain unverified.

### 2.5 Later expanded ZAMICORE specification

The historical `ZAMICORE Specification` and `ARCHITECTURE_SUMMARY` contain broader proposals for semantic structures, action graphs, proof/evidence processing, orchestration, synchronization, multimodal expansion and system safety.

The later `SPEC_DRAFT.md` grew to include additional conceptual sections, including cognitive triad, graph federation, replay/consolidation, and the four-quadrant memory model.

**Classification:** expanded conceptual architecture. Keep it as a dated historical design line; do not silently promote every proposal in it to an accepted invariant or implemented feature.

### 2.6 RRE — Reasoning Regime Experiment

The current `main/README.md` describes RRE as an experiment for studying hidden-state trajectories and topological stability during code generation. It describes a Python package layout and imports expected by `tests/test_smoke.py`.

However:
- the current tree contains the README, the smoke test, workflow and repository metadata, but not the Python modules listed in the README;
- the inspected repository commit history contains the ZAMICORE documents and C artifacts described above, but has not established that the claimed RRE Python implementation was committed here;
- the README itself points to a separate repository named `rre-reasoning-regimes`.

**Classification:** separate experimental research line. The repository currently contains an RRE description and test scaffold, but the implementation is not confirmed in this repository. Do not describe it as a working implementation until its source is located and inspected. The referenced Zenodo archive has not been inspected as part of this inventory.

### 2.7 Mind Square

The branch `research/mind-square` contains a deliberately high-level research note only:
- [Mind Square research note](https://github.com/bibishaki/zamicore/blob/research/mind-square/mind-square/README.md).

It states that this is an independent early-stage research concept and intentionally provides no implementation, internal architecture, data structures or operating mechanisms.

**Classification:** later independent research direction. Its broad chronological place in the research history may be recorded, but no direct technical dependency on a particular ZAMICORE component is established by the public note. Keep it separate from the Q1–Q4 historical memory model and preserve its deliberately abstract disclosure level.

## 3. Provisional relationship map

The following is a historical/research interpretation, not a claim that one implementation directly evolved into another:

1. Early state-vector, storage and inference proposals formed the first ZAMICORE technical line.
2. The v1.0 master architecture integrated storage, inference, semantic organization and orchestration into one proposed system.
3. The v2.3 documents and C artifacts explored more specific waveguide, drift, frame-buffer, storage and vector-primitive mechanisms.
4. RRE is a distinct experimental line concerned with observing and comparing reasoning trajectories; its implementation is not confirmed in this repository.
5. Mind Square is a later, separately named research concept. It may be presented as a subsequent research direction in the repository chronology, but its technical lineage should not be asserted or exposed by this inventory.

The Q1–Q4 memory model belongs inside the historical ZAMICORE line. It is not the Mind Square concept.

## 4. Proposed archival structure

This is a target structure for the next organization step, not a record of completed file moves:

```text
docs/
  history/
    development-timeline.md
    repository-inventory.md
  archive/
    early-specifications/
    master-architecture-v1/
    waveguide-and-inference/
    drift-zone/
    frame-buffer-and-execution/
    storage-and-strata/
    semantic-primitives/
    memory-model-q1-q4/
    expanded-architecture/
  research/
    rre/
mind-square/
  README.md
```

Source code artifacts should be kept separate from prose specifications, for example under an archival `src/` and `include/` subtree with clear historical labels. Do not present archival code as a current build target unless it is restored, reviewed and tested.

## 5. Repository facts and constraints

- Current `main` snapshot: commit `6f09c9e1f6c40f3fae05af2a56c5713ce429d4f4`.
- `maintenance/repository-organization` was created from the same commit and is the working branch for this effort.
- `research/mind-square` is separate and contains one README-only commit beyond `main`.
- The repository license is BSD 2-Clause. Do not relabel it as MIT. Historical components must retain their applicable licensing context when moved.
- The existing `v0.1.0` release is historical; no new release or tag is part of this work.
- The DOI-linked Zenodo archive has not been inspected. No claims are made here about its contents.
- No changes have been made to `main`, the existing release, tags, Astra, or any other project.

## 6. Work completed on the organization branch

1. A file-level source register was created with original paths, source blob identities, provenance links, classifications and archive destinations.
2. Multiple revisions of the evolving specifications and stratum format were retained separately.
3. Historical specification and source artifacts were restored under `archive/` by reusing their original Git blob objects.
4. The RRE description, test scaffold, CI draft and legacy Makefile were copied into the archive. Their stale root copies were removed from the organization branch after archival.
5. The root README was replaced with a deliberately general technical overview. Citation and future Zenodo metadata were aligned with the repository's current archival/research role.

## 7. Remaining review before any change to main

1. Review the public-facing README, archive index, citation metadata and source register as one coherent set.
2. Decide whether the archived technical material is appropriate to expose in the public repository branch or whether selected historical material should remain outside the public tree.
3. Check any licensing implications for specific historical artifacts before further redistribution.
4. Confirm whether the historical `v0.1.0` release and Zenodo record should remain as they are; no release or tag changes have been made.
5. Only after explicit approval, consider merging the organization branch into `main`.

**No historical source blob was rewritten.** Root scaffolding was removed only after its original blob had been preserved under `archive/`.
