# AFDIS Digital Farm ID — Architecture and Reference Framework

!!! info "Name"
    The **Digital Farm ID** was earlier called *Farm eID*. It was renamed because "eID" suggested an electronic identification means like PID or EBWOID, whereas the Digital Farm ID is an attestation about a farm.

!!! warning "Draft for discussion — v0.2-draft"
    This is a working draft. It is not normative and has not been adopted by AFDIS, the Member States or the European Commission. Statuses such as *Agreed*, *Recommended* or *Proposed* are design positions of the AFDIS Digital Farm ID discussion.

The **AFDIS Digital Farm ID** is an electronic attestation that identifies an **agricultural holding (a farm)** and lists the **fields** it manages. It is issued by a competent **national agricultural authority** as a **public electronic attestation of attributes (PubEAA)** in **SD-JWT VC** format, and held in the wallet of the farm's holder:

- the **EUDI Wallet** with **PID**, when the holder is a natural person;
- the **European Business Wallet (EBW)** with **EBWOID**, when the holder is a business, operated by its owner or legal representative with their own EUDI Wallet.

This Architecture and Reference Framework (ARF) describes the Digital Farm ID as a **sector-specific profile of the EUDI ARF v3.0.0 and eIDAS 2.0**. It reuses EUDI roles, trust model, formats and protocols, and adds only what agriculture needs: farm and field identity, the farmer binding, agricultural semantics and AFDIS issuer authorisation.

## At a glance

```mermaid
flowchart LR
    F["Farmer<br/>(natural person, PID)"]
    EW["EUDI Wallet<br/>PID"]
    EBW["European Business Wallet<br/>EBWOID"]
    A["Digital Farm ID · Farm A<br/>farm_id + fields[]"]
    B["Digital Farm ID · Farm B<br/>farm_id + fields[]"]
    F -->|holds| EW
    F -->|operates as owner or<br/>legal representative| EBW
    EW -->|holds farm of a<br/>natural person| A
    EBW -->|holds farm of a<br/>business| B
```

| Topic | Position in this draft |
|---|---|
| Identified object | One Digital Farm ID per **farm = agricultural holding**; its fields are listed inside as `fields[]` |
| Identifier | `farm_id` in a country-prefixed EU format, e.g. `SI.AFDIS.FARM.000456`; `holding_nr` is the national register reference |
| Format | SD-JWT VC, `vct = urn:eu:afdis:digital-farm-id:1` |
| Disclosure | Each field and the national holding number are selectively disclosable |
| Lifecycle | Any change of fields, holder, key or validity produces a new version; the old one is revoked at once |
| Semantics | Hash-pinned AFDIS context and vocabulary attached to the credential type; no links inside the credential |
| Trust | AFDIS scheme governance on top of the eIDAS / EUDI trusted lists; federated, issuer-managed status lists |

## How to read this document

| Part | Content |
|---|---|
| [Chapter 1](arf/01-introduction.md) | Scope, objectives, conventions |
| [Chapters 2–3](arf/02-use-cases.md) | Use cases, roles and the identity model |
| [Chapters 4–6](arf/04-digital-farm-id-attestation.md) | The attestation, the architecture and agricultural semantics |
| [Chapters 7–9](arf/07-lifecycle.md) | Lifecycle, trust and governance, reference workflows |
| [Chapter 10](arf/10-relation-to-eudi-arf.md) | What is inherited, profiled and added relative to the EUDI ARF |
| [Annexes](annexes/annex-1-glossary.md) | Glossary, requirements, attestation rulebook, decision register, open questions |
