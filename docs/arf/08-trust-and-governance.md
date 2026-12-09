# 8. Trust and governance

## 8.1 Two governance layers

eIDAS answers *"is this a recognised PubEAA provider?"*; AFDIS answers *"may it issue Digital Farm IDs?"*.

| Layer | Who | What |
|---|---|---|
| **AFDIS scheme governance** | AFDIS with DG AGRI and participating Member States | Rulebook, issuer eligibility, AFDIS issuer registry and catalogue, schema and context versions |
| **eIDAS / EUDI trust infrastructure** | Member States, European Commission | National trusted lists, EU List of Trusted Lists, PubEAA providers |

There is **no parallel cryptographic trust infrastructure**: AFDIS authorisation is an additional, sector-level check on top of eIDAS trust.

```mermaid
flowchart TB
    AF["AFDIS scheme governance<br/>rulebook · issuer eligibility · AFDIS registry · catalogue"]
    EI["eIDAS / EUDI trust infrastructure<br/>trusted lists · LOTL · PubEAA providers"]
    SI["Slovenia<br/>authorised issuer"]
    FR["France<br/>authorised issuer"]
    MS["Other MS<br/>authorised issuer"]
    AF --> SI & FR & MS
    EI --> SI & FR & MS
```

DG AGRI's legal role in approving or withdrawing issuer eligibility still has to be agreed ([Annex 5, Q10](../annexes/annex-5-open-questions.md)).

## 8.2 Issuer

| Aspect | Position | Status |
|---|---|---|
| Issuer | Competent national agricultural authority or authorised public body | Proposed target |
| Qualification | PubEAA under eIDAS Art. 45f, Annex VII: conformity assessment and Member State notification | Proposed target |
| Discovery | eIDAS trusted lists + AFDIS issuer registry | Recommended |

## 8.3 Federated revocation

| Aspect | Position |
|---|---|
| Revocation authority | The national Digital Farm ID issuer |
| Status publication | Issuer or its authorised operator |
| Status format | Common EUDI-compatible status list |
| Issuer discovery | Trusted lists + AFDIS authorisation |
| EU governance | Common rules on freshness, availability and interoperability |

## 8.4 Status validation

The verifier **checks status on every presentation**, using a cached, authenticated status list. The maximum status-list age is set by risk assessment. If no fresh status is available, the verifier **rejects** the presentation (fail-closed). There is **no public, searchable list** of farmers or fields. See requirement `DFID-REV-001` in [Annex 2](../annexes/annex-2-high-level-requirements.md).

## 8.5 Catalogue

The AFDIS catalogue publishes, per `vct` version, the hash-pinned semantic and schema package described in [chapter 6](06-agri-semantics.md). It is distributed to verifiers in advance, like trusted lists. Who hosts and governs it is open.
