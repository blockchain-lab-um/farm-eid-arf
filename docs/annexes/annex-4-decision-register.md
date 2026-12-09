# Annex 4 — Decision register

Statuses are AFDIS design positions, not adopted EU requirements. Each row is a candidate architecture decision record.

## A4.1 Current decisions

| # | Decision | Resolution | Status |
|---|---|---|---|
| D-01 | Identified object | Farm = agricultural holding; fields as an individually disclosable list | Agreed |
| D-02 | Nature of Digital Farm ID | Credential holding a nationally assigned farm identifier in an EU-defined format | Agreed |
| D-03 | Holder | Holder of the holding via EUDI Wallet (PID) or EBW (EBWOID), by legal form | Agreed |
| D-04 | Farm-to-farmer relationship | Attested directly within the Digital Farm ID; no separate relationship credential | Agreed |
| D-05 | Field entries | `field_id` + `registry_ref`; no crop, area or geometry | Agreed |
| D-06 | Field disclosure | Each `fields[]` element selectively disclosable | Agreed |
| D-07 | Reissuance | Immediately on every change; annual cycle only sets expiry | Agreed |
| D-08 | Identifier format | `<country>.AFDIS.<type>.<serial>`, as for PID namespaces | To specify |
| D-09 | Credential type | `vct = urn:eu:afdis:digital-farm-id:1` | Proposed |
| D-10 | Binding mechanism | `farm_id` + issuer-attested identity binding + wallet key | Recommended |
| D-11 | Credential category | PubEAA, subject to eIDAS Art. 45f compliance | Proposed target |
| D-12 | Issuer | Competent national agricultural authority or authorised public body | Proposed target |
| D-13 | Governance | AFDIS sector scheme on top of EUDI / eIDAS trust infrastructure | Recommended |
| D-14 | Revocation | Issuer-managed, federated status lists | Recommended |
| D-15 | Status validation | Mandatory on every presentation, with freshness limits; fail-closed | Proposed requirement |
| D-16 | Agricultural semantics | Hash-pinned AFDIS context and vocabulary attached to the type; no links in credentials | Recommended |
| D-17 | Wallet format and protocols | SD-JWT VC; EUDI issuance and presentation profiles | Recommended |
| D-18 | Data references | Datasets reference `field_id`; farm-related EAAs reference `farm_id` | Recommended |
| D-19 | Name | **Digital Farm ID** (formerly *Farm eID*) | Agreed |

## A4.2 Rejected alternatives

| # | Alternative | Reason for rejection |
|---|---|---|
| R-01 | **One Digital Farm ID per field** (field-level model) | Many credentials per farmer; the credential would not identify the CAP unit (the holding); the holding becomes a confusing intermediate link; the name "Digital Farm ID" would not fit. Per-field validity and revocation were its main advantage. |
| R-02 | Separate relationship credential between farm and farmer | Adds a credential and a lifecycle without benefit; the issuer can attest the link directly. |
| R-03 | Resolvable URLs or `@context` inside the credential | Phone-home, runtime-fetch integrity risk, correlation, reissuance on link change. |
| R-04 | W3C VC Data Model 2.0 with JSON-LD, secured with SD-JWT | Not a PubEAA common format in EUDI ARF v3.0.0. |
| R-05 | Short-lived (≤ 24 h) credentials instead of revocation | Fields and holders change unpredictably; frequent reissuance to all farmers is impractical. |
| R-06 | National holding number as `farm_id` | National numbering may change and is not EU-harmonised; kept as `holding_nr`. |
| R-07 | The name **Farm eID** | Falsely suggested an electronic identification means like PID or EBWOID. The credential is an attestation about a farm, not an identity of a person or entity. |
