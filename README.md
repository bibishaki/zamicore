# ZAMICORE

[![License: BSD 2-Clause](https://img.shields.io/badge/License-BSD_2--Clause-blue.svg)](LICENSE)
[![Research archive](https://img.shields.io/badge/Repository-research%20archive-informational.svg)](#repository-status)

ZAMICORE is an independent research repository for exploratory work on structured computational systems, state representation, information organization, and dynamic processing.

The repository brings together research records from different stages and directions. These materials should not be interpreted as one unified architecture or as evidence of a complete, production-ready software system.

## Repository status

**Current role: research archive and project index.**

- Historical specifications and source artifacts are preserved under [`archive/`](archive/README.md).
- The development history and source provenance are documented in [the repository inventory](docs/history/REPOSITORY_INVENTORY.md) and [the source register](docs/history/SOURCE_REGISTER.md).
- Archived source files are retained for research and reference. Their presence does not imply that they currently build, run, or satisfy the claims in the corresponding design documents.
- The repository does not currently provide a unified, supported runtime or a verified end-to-end implementation.

## Research directions

The repository history contains several distinct lines of work. They are kept separate rather than presented as a single continuously implemented system.

- **Historical ZAMICORE architecture** — preserved as dated specifications and source artifacts in the archive.
- **RRE (Reasoning Regime Experiment)** — a separate experimental line described in historical repository material. Its Python implementation has not been confirmed in this repository; the former description and test scaffold are retained in [the RRE archive](archive/research/rre/RRE_historical_README.md).
- **Mind Square** — an independent early-stage research concept, documented separately and intentionally kept at a high level in the [`research/mind-square` branch](https://github.com/bibishaki/zamicore/tree/research/mind-square).

These directions have different scopes and should not be conflated. The repository archive records historical material; it does not establish that every proposal was implemented or experimentally validated.

## Archive and provenance

Start with the [archive guide](archive/README.md). Historical files are grouped by research topic and document generation. Where multiple revisions exist, they are retained separately.

The [repository inventory](docs/history/REPOSITORY_INVENTORY.md) reconstructs the development sequence. The [source register](docs/history/SOURCE_REGISTER.md) records original paths, Git object identities, and proposed archival locations.

## License and citation

The repository is distributed under the **BSD 2-Clause License**. See [LICENSE](LICENSE).

For citation metadata, see [CITATION.cff](CITATION.cff). The existing `v0.1.0` release is a historical repository record; it should not be taken as a claim that the current archive is a supported software release.
