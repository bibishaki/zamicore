# ZAMICORE Historical Source Register

**Status:** provisional file-level register for archival work.  
**Snapshot used for paths and blob identities:** historical tree immediately before the September 9, 2026 cleanup, commit `256a366a4c84974e0775fe637063a7024d4eb042`, plus the subsequent September 7–9 source additions where noted.

This register records provenance, not validation. A Git blob proves that a file existed in repository history; it does not prove that the file compiled, ran, or matched the claims in its accompanying specification.

| Historical path | Historical blob SHA | Source/addition commit | Classification | Proposed destination |
|---|---|---|---|---|
| `SPEC.md` | `761c62fb04ca4b0ecfce82dde24bcd69181a1fdc` | [30965f24](https://github.com/bibishaki/zamicore/commit/30965f24a2973d015da4b98a9d7b1ec5a013e71e) | Early state-vector / inference specification | `archive/early-specifications/` |
| `SPEC_DRAFT.md` (expanded snapshot) | `0c8a764ec17f66b4e3187157872ca8676bfde303` | [7274f4aa](https://github.com/bibishaki/zamicore/commit/7274f4aa604561126754cb79203c6b1f8266bb92) | Evolving master design draft; expanded and internally layered snapshot | `archive/specifications/early/SPEC_DRAFT.md` |
| `SPEC_DRAFT.md` (master-architecture snapshot) | `8036a3bec77bfcc0bdd355bdd5bc33c6c748e604` | [bd4368eb](https://github.com/bibishaki/zamicore/commit/bd4368ebd92d8e797ca2d9c8f61bd3693735e69d) | Earlier consolidated snapshot of the evolving draft | `archive/specifications/early/SPEC_DRAFT_master-snapshot.md` |
| `include/ARCHITECTURE_DRAFT.md` | `789d76cd55af4678e4288572f9f0d43b810c3653` | [9048ea6a](https://github.com/bibishaki/zamicore/commit/9048ea6ad8d3c05db111f5881bef14b229f0c031) | Early architecture draft | `archive/early-specifications/` |
| `include/ARCHITECTURE_SUMMARY.md` | `d41adbba9332116c2a40d1f585041bc5613e4aaf` | [48864eed](https://github.com/bibishaki/zamicore/commit/48864eede65d3c223d9c785033cece342b79844f) | Integrated architecture summary | `archive/expanded-architecture/` |
| `include/ZAMICORE (Master Architecture Specification v1.0` | `76804f60d21c0e021b56659339671f187e1d1dec` | [bd4368eb](https://github.com/bibishaki/zamicore/commit/bd4368ebd92d8e797ca2d9c8f61bd3693735e69d) | Master architecture v1.0; includes Q1–Q4 memory model | `archive/master-architecture-v1/` |
| `README.md` (early cognitive-OS overview snapshot) | `212ec80813d2632873dc13e0f8f3e622ef65724f` | [acdeee0e](https://github.com/bibishaki/zamicore/commit/acdeee0ee06cee6edb00906b84941245893961b4) | Early ZAMICORE overview and cognitive-OS description; not the waveguide v2.3 master text | `archive/specifications/expanded/ZAMICORE_early_cognitive_os_overview.md` |
| `README.md` (initial waveguide specification snapshot) | `9ca77a392773bcb09ce481404b87daa3acaff739` | [6a031451](https://github.com/bibishaki/zamicore/commit/6a03145156cdab51886d656f8c366111ecc22bd1) | Initial waveguide v2.3 specification | `archive/specifications/v2.3/ZAMICORE_v2.3_initial_waveguide_spec.md` |
| `README.md` (updated waveguide specification snapshot) | `f20037497fa1176c155a11009893f50ca8047a1f` | [4a643ffc](https://github.com/bibishaki/zamicore/commit/4a643ffcb7035d33df6e623002feb6652dff632f) | Updated waveguide v2.3 specification with later I/O/storage sections | `archive/specifications/v2.3/ZAMICORE_v2.3_updated_waveguide_spec.md` |
| `SPEC_v2.3/v2.3.1` | `6bc60e7fae0d2be17004a31d030314a05bc8aa27` | [0d89c379](https://github.com/bibishaki/zamicore/commit/0d89c379b984e6635876d9a075dfc7b4d077cc78) | v2.3.1 extension: drift geometry and related refinements | `archive/drift-zone/` |
| `SPEC_v2.3/v.2.3.2` | `18f100c7839b36b2d18b9f867052d52d6c589821` | [9740352f](https://github.com/bibishaki/zamicore/commit/9740352f71d25074cdd557d3a4311bfb71011fea) | v2.3.2 decision/status note | `archive/waveguide-and-inference/` |
| `The physical and matical_model_Drift Zone` | `44da9891599e0d3a1b4d680a1c7fa3c9a5527924` | [1de7c13c](https://github.com/bibishaki/zamicore/commit/1de7c13ce4cf8ad5b8a43898250e4b0164136d3e) | Drift-zone mathematical model | `archive/drift-zone/` |
| `ZAMICORE Specification` | `681f94834200bc292169b8054a9f7dd889407bb0` | [bcf6a56c](https://github.com/bibishaki/zamicore/commit/bcf6a56c9ff58c72bad239add21d4efc091dfda7) | Expanded cognitive-core specification | `archive/expanded-architecture/` |
| `include/zami_frame.h` | `2b74160a7814c77701ce8be14cca770fc4ee8d44` | [6b6924fc](https://github.com/bibishaki/zamicore/commit/6b6924fc47fd9ee80309de3b435facd7bc939dd4) | Frame-buffer interface | `archive/source/include/` |
| `include/zami_storage_layout.h` | `0a71d2cf83f3ea2e8a26436a9c3b34860cc8b85d` | [1607b3de](https://github.com/bibishaki/zamicore/commit/1607b3def1af24b859ecf5ef443e24a9cc09160b) | Storage-layout interface | `archive/source/include/` |
| `include/zami_code_mode.h` | `7d7be1e17b388bcc11338b321996e89d6b58242a` | [e91af1b4](https://github.com/bibishaki/zamicore/commit/e91af1b49f62dc2525fb6795a6e2928bcf326eb6) | Code-artifact mode interface | `archive/source/include/` |
| `include/zami_profile.bin` | `015e03169a815635396b798dcf38aeaf79c3212c` | [7310da66](https://github.com/bibishaki/zamicore/commit/7310da66b6efef8c4acdab4467a1093b6e361734) | Profile-format artifact; extension suggests binary, but historical blob content is text-like C declarations | `archive/source/profile-artifacts/` |
| `include/zami_frame_buffer.h` | `b38484197dfe98f01e3721dafd5e51cd2023d05a` | [a912e997](https://github.com/bibishaki/zamicore/commit/a912e99720935de6802dac9d2c9a0b8ccecde82a) | Cognitive frame-buffer interface | `archive/source/include/` |
| `include/zamicore_stratum.h` (v1.0-era revision) | `e6e1de684ccb335554329bc78c4d74ad4abf01e2` | [949c62d3](https://github.com/bibishaki/zamicore/commit/949c62d3d27f6a6b4ad1b81c477169581af505cf) | 4 KB stratum format, earlier revision | `archive/source/include/zamicore_stratum_v1.0.h` |
| `include/zamicore_stratum.h` (later revision) | `7f78de755adb5b8a6186c50414a1b583b1b8780e` | [27a02aa5](https://github.com/bibishaki/zamicore/commit/27a02aa52945fca31bf3aaf793f43dfa8eaaa520) | Later 4 KB stratum format revision | `archive/source/include/zamicore_stratum_v2.3.h` |
| `include/zamicore_io.c` | `d4fdcacbcde1430be015df1a1bc8878b0944d538` | [c8f57d48](https://github.com/bibishaki/zamicore/commit/c8f57d48e1a5fcfe5ca0a87dfa755662a4d1683c) | I/O / integrity source artifact | `archive/source/io/` |
| `include/zamicore_math.c` | `b52431208420d25dd9df9219334c5ccace32c162` | [a25db0c5](https://github.com/bibishaki/zamicore/commit/a25db0c591bb3b2e2fcc8b80b20b18c1aeaa280a) | Vector-math source artifact | `archive/source/math/` |
| `include/zamicore_barycenter.h` | `57170036756bf2d540af01081888636e79912033` | [5a1a9f4a](https://github.com/bibishaki/zamicore/commit/5a1a9f4ad9623765806a9f504c5e0cd62d2e1ff6) | Semantic barycenter interface and embedded implementation notes | `archive/semantic-primitives/` |
| `include/zamicore_waveguide.h` | `b7bd98687bd564b6c7a4917a1a64a83d46dfbaa3` | [483d854c](https://github.com/bibishaki/zamicore/commit/483d854c95840b5ff02b5a8420760617afd88357) | Waveguide interface and embedded implementation notes | `archive/source/waveguide/` |
| `include/zamicore_primitives.h` | `c6fe62a18e1b91d59ff2e25d6e6aa568027c59f0` | [bf58a694](https://github.com/bibishaki/zamicore/commit/bf58a694c6b1bae8a02b4b6ffded8552873dde17) | Seven-primitive interface catalogue | `archive/semantic-primitives/` |
| `src/core/zamicore_verify.c` | `d6df79a8db2b57d8966e04ef67038960591f2204` | [712e70e3](https://github.com/bibishaki/zamicore/commit/712e70e398bbabe69251ed65d57c2377029a7279) | Verification source artifact | `archive/source/verification/` |

## Notes on provenance and classification

1. The source paths above are historical paths. The proposed destinations are not yet populated.
2. Some documents contain multiple successive sections or pasted revisions. Before moving them, decide whether to preserve the original as one source file and add an editorial index, or split only where provenance can be established safely.
3. `SPEC_DRAFT.md` is especially large and internally layered. Preserve its original blob unchanged; any normalized edition should be a separate derivative with links to the source.
4. The Q1–Q4 model is recorded under `archive/memory-model-q1-q4/`; it must not be renamed Mind Square.
5. The RRE README and smoke-test scaffold are current repository artifacts but are not part of this historical C/source register. RRE needs a separate provenance check.
6. No build, test, or runtime validation is implied by this register.


## Additional revision notes

- The waveguide v2.3 specification exists in multiple root-README snapshots. The archive now preserves the initial snapshot (`9ca77a39...`) and a later updated snapshot (`f2003749...`) separately. The early cognitive-OS overview (`212ec808...`) is a different document and is archived under `specifications/expanded/`, not mislabeled as the waveguide specification.
- The evolving `SPEC_DRAFT.md` is preserved in two snapshots: the expanded 600 KB version and an earlier 148 KB master-architecture snapshot.
- The 4 KB stratum header also has at least two historical revisions, both retained separately.
- These files were restored by reusing their original Git blob objects. Their archived blob IDs therefore match the historical source IDs.


## RRE and root scaffolding archived during repository cleanup

| Historical path | Historical blob SHA | Source snapshot | Classification | Archived destination |
|---|---|---|---|---|
| `README.md` (RRE description) | `0cb181a401d6348313e5a546ea5d8bada9c6143b` | `main` at `6f09c9e1f6c40f3fae05af2a56c5713ce429d4f4` | RRE overview and proposed Python package structure; implementation not confirmed in this repository | `archive/research/rre/RRE_historical_README.md` |
| `tests/test_smoke.py` | `c95d551933c8cd8b89393342265f73f2f8efa2f2` | Same `main` snapshot | Smoke-test scaffold importing modules absent from the repository tree | `archive/research/rre/tests/test_smoke.py` |
| `workflows/ci.yml` | `bf746d69adff16a6d4a3c42bf49a2cd326ae0362` | Same `main` snapshot | Historical CI draft; stored under `workflows/`, not GitHub's active `.github/workflows/` path | `archive/research/rre/ci.yml` |
| `Makefile` | `c9313f4d3d2200f08cc6d010c701f9adb6860e74` | Same `main` snapshot | Historical C verification build recipe; references a source path absent from the current root tree | `archive/source/build/Makefile_historical` |

The root copies of these scaffolding files were removed from the organization branch only after archival copies were created. This does not claim that RRE or the C verification prototype was successfully built or tested.
