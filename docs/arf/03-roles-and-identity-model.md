# 3. Roles and identity model

## 3.1 Identity subjects

Three subjects are kept distinct:

| Subject | Identified by | Wallet | Issued by |
|---|---|---|---|
| Natural-person farmer | **PID** | EUDI Wallet | Member State PID provider |
| Business farmer (legal entity) | **EBWOID** (EUID where applicable) | European Business Wallet (EBW) | QTSP or public-sector body, from business registers |
| Farm (agricultural holding) and its fields | **Digital Farm ID** (`farm_id`, `fields[]`) | The holder's EUDI Wallet or EBW | Authorised national agricultural authority, as PubEAA |

The Digital Farm ID identifies **the farm**, not the farmer and not a single field. The farmer identifier stays in the PID or EBWOID.

## 3.2 Farmer, farms and wallets

A farmer may hold farms personally, through a company, or both. Each farm (holding) has exactly one Digital Farm ID, issued to the **holder of the holding**:

- a holding held by a **natural person** → Digital Farm ID in that person's **EUDI Wallet**, bound via PID;
- a holding held by a **business** → Digital Farm ID in the company's **EBW**, bound via EBWOID.

An EBW is always operated by natural persons — the owner or a legal representative — who authenticate with their own EUDI Wallet (PID).

```mermaid
flowchart LR
    F["Farmer<br/>natural person (PID)"]
    EW["EUDI Wallet<br/>PID"]
    EBW["European Business Wallet<br/>EBWOID (the company)"]
    FA["Farm A · SI.AFDIS.FARM.000456<br/>fields 001–014"]
    FB["Farm B · SI.AFDIS.FARM.000789<br/>fields 021–026"]
    FC["Farm C · AT.AFDIS.FARM.000112<br/>fields 101–109"]
    F --> EW
    F --> EBW
    EW -. "logs in with PID as<br/>owner / legal representative" .-> EBW
    EW -->|Digital Farm ID| FA
    EBW -->|Digital Farm ID| FB
    EBW -->|Digital Farm ID| FC
```

!!! question "Open question"
    Whether a farmer must be a business in every Member State, or whether the natural-person route remains allowed everywhere, is still open ([Annex 5, Q1](../annexes/annex-5-open-questions.md)).

## 3.3 Roles

| Role | Description |
|---|---|
| **Holder** | The holder of the agricultural holding: a natural person (EUDI Wallet) or a business (EBW). Members of a holding act through mandates. |
| **Issuer** | A competent national agricultural authority (for example a Ministry of Agriculture) authorised under the AFDIS scheme and recognised as PubEAA provider. |
| **Authentic sources** | National agricultural registers: holding register, LPIS / IACS, land parcel register. |
| **Verifier (relying party)** | Paying agencies, inspection bodies, certifiers, buyers, processors, data space operators. |
| **AFDIS scheme operator** | Governs the rulebook, issuer eligibility, the AFDIS issuer registry and catalogue, and schema versions, together with DG AGRI and the Member States. |
| **Status service** | Issuer-operated (or delegated) publication of status lists. |
| **Other attestation providers** | For example organic control bodies issuing certificates that reference `farm_id`. |
| **Data consumers** | Parties receiving agricultural datasets through data space connectors, not through the wallet. |

## 3.4 The register chain

In the national register (IACS), fields belong to a holding and the holding has a holder. At issuance the issuer follows this chain and signs the result; verifiers never query national registers.

```mermaid
flowchart LR
    subgraph Register["National register (authoritative)"]
        direction LR
        R1["Fields<br/>e.g. GERK units"] --> R2["Holding<br/>e.g. KMG-MID 100234567"] --> R3["Holder<br/>person or company"]
    end
    subgraph FarmEID["Digital Farm ID (signed by the issuer)"]
        direction LR
        C1["fields[]<br/>field_id + registry_ref"]
        C2["farm_id + holding_nr"]
        C3["farmer_binding"]
    end
    R1 -.-> C1
    R2 -.-> C2
    R3 -.-> C3
```

A verifier cannot query 27 national registers, and a holding may have several members, so the issuer states the result once, signed. Any change of fields or holder leads to a reissued Digital Farm ID ([chapter 7](07-lifecycle.md)).

## 3.5 Two bindings

| Binding | When | How | Proves |
|---|---|---|---|
| **Identity binding** | At issuance | The issuer authenticates the farmer with PID or EBWOID, resolves the holding, and writes `farmer_binding` | Which holder the farm belongs to |
| **Holder binding** | At presentation | The Digital Farm ID is bound to a wallet key (`cnf`); the wallet signs the presentation with it | That the presenter controls the credential |

Both are needed: key control alone does not prove entitlement (EUDI ARF ACP_01–07), and `farmer_binding` alone could be replayed. For a natural person, `farmer_binding` should avoid embedding national personal identifiers; its exact content is open ([Annex 5, Q4](../annexes/annex-5-open-questions.md)).
