# AFDIS Digital Farm ID — Architecture and Reference Framework (draft)

> **Status: draft for discussion (v0.2-draft).** Nothing in this repository is normative or adopted. Statuses such as *Agreed* or *Recommended* are design positions of the AFDIS Digital Farm ID discussion, not EU requirements.

This repository holds the draft **Architecture and Reference Framework (ARF) for the AFDIS Digital Farm ID**: a credential that identifies an **agricultural holding (farm)** and lists its **fields**, issued by a national agricultural authority as a **PubEAA** in **SD-JWT VC** format to the farmer's **EUDI Wallet** (natural person, PID) or **European Business Wallet** (business, EBWOID).

The Digital Farm ID ARF is a **sector-specific profile of the EUDI Architecture and Reference Framework (v3.0.0) and eIDAS 2.0**, not an independent identity framework. It follows the structure of the EUDI ARF: a main document plus annexes.

## Contents

| Part | File |
|---|---|
| Home | [`docs/index.md`](docs/index.md) |
| ARF main document, chapters 1–10 | [`docs/arf/`](docs/arf/) |
| Annex 1 — Glossary | [`docs/annexes/annex-1-glossary.md`](docs/annexes/annex-1-glossary.md) |
| Annex 2 — High-level requirements | [`docs/annexes/annex-2-high-level-requirements.md`](docs/annexes/annex-2-high-level-requirements.md) |
| Annex 3 — Digital Farm ID attestation rulebook | [`docs/annexes/annex-3-attestation-rulebook.md`](docs/annexes/annex-3-attestation-rulebook.md) |
| Annex 4 — Decision register | [`docs/annexes/annex-4-decision-register.md`](docs/annexes/annex-4-decision-register.md) |
| Annex 5 — Open questions | [`docs/annexes/annex-5-open-questions.md`](docs/annexes/annex-5-open-questions.md) |

## Reading the site

Published site: <https://blockchain-lab-um.github.io/farm-eid-arf/> (rebuilt on every push to `main`).

To read it locally:

The documentation is built with [MkDocs](https://www.mkdocs.org/) and the [Material](https://squidfunk.github.io/mkdocs-material/) theme. Diagrams are written in Mermaid inside the Markdown files.

```bash
pip install -r requirements.txt
```

```bash
mkdocs serve
```

Then open <http://127.0.0.1:8000>. `mkdocs build` writes a static site to `site/`.

## Licence

The text of this Architecture and Reference Framework is licensed under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE`](LICENSE).

## Authors

Blockchain Lab:UM, Faculty of Electrical Engineering and Computer Science, University of Maribor, as subcontractor to ITC – Innovation Technology Cluster (Murska Sobota), within the AFDIS partnership.
