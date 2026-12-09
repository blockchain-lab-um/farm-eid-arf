# 5. Architecture

## 5.1 Logical layers

The Digital Farm ID ARF extends the EUDI ARF in six logical layers. These are responsibilities, not six deployed systems.

| # | Layer | Content |
|---|---|---|
| 6 | Applications and relying parties | Agricultural administration, CAP services, data spaces, supply chains |
| 5 | Verification and interoperability | Credential verification, identity matching, cross-border trust |
| 4 | Wallet and presentation | EUDI Wallet / EBW, credential storage, holder binding |
| 3 | Credential issuance and lifecycle | Digital Farm ID issuance, renewal, reissuance, revocation |
| 2 | Authoritative agricultural sources | Holding register, LPIS / IACS, land parcel register |
| 1 | Identity and trust foundation | PID, EBWOID, eIDAS trust services, national authorities |

## 5.2 Components

```mermaid
flowchart LR
    REG[("National agricultural<br/>registers")]
    ISS["Digital Farm ID issuer<br/>(national agricultural authority)"]
    STS["Status service<br/>(status lists)"]
    W["Holder wallet<br/>EUDI Wallet / EBW"]
    V["Verifier"]
    TL["eIDAS trusted lists<br/>+ AFDIS issuer registry & catalogue"]
    REG -->|holding, fields, holder| ISS
    ISS -->|OpenID4VCI: Digital Farm ID| W
    ISS -->|publishes| STS
    W -->|OpenID4VP: presentation| V
    V -->|issuer trust| TL
    V -->|fresh status| STS
```

| Interface | Protocol / mechanism |
|---|---|
| Register → issuer | National, out of scope |
| Issuer → wallet | OpenID4VCI, as profiled by the EUDI ARF |
| Wallet → verifier | OpenID4VP, as profiled by the EUDI ARF |
| Verifier → trust | eIDAS trusted lists, AFDIS issuer registry |
| Verifier → status | Cached, authenticated status lists |

## 5.3 Credentials versus datasets

Credentials and datasets travel on **separate channels**:

- **Channel 1 — wallet ↔ verifier:** the wallet presents small, signed attestations (PID or EBWOID, Digital Farm ID, other EAAs) via OpenID4VP.
- **Channel 2 — connector ↔ connector:** full datasets (sensor readings, crop records) move between data space connectors under the Dataspace Protocol (contract and transfer), **never through the wallet**.

```mermaid
flowchart LR
    subgraph Wallet["Farmer's wallet (EUDI Wallet or EBW)"]
        PID["PID / EBWOID"]
        FE["Digital Farm ID"]
        BIO["Bio/Eco certificate EAA"]
        MEM["Data space membership EAA"]
    end
    subgraph IT["Farmer's own IT · data space connector"]
        DS1["crop_records.parquet"]
        DS2["sensor readings"]
    end
    V["Verifier<br/>buyer, certifier, paying agency"]
    C["Data consumer<br/>processor, advisor, research"]
    Wallet -->|"Channel 1 · OpenID4VP<br/>attestations"| V
    IT -->|"Channel 2 · Dataspace Protocol<br/>datasets"| C
    FE -. "field_id" .- DS1
```

The verifier and the data consumer may be the same organisation, but these are two separate interactions. The membership EAA is presented when joining the data space; datasets then move connector to connector.

## 5.4 Which identifier other artefacts reference

| Artefact | References | Why |
|---|---|---|
| **Datasets** (e.g. `crop_records.parquet`) | `field_id` | A field keeps its `field_id` when it moves to another farm, so historic records stay valid. A stored `farm_id` would go stale. |
| **Farm-related EAAs** (e.g. organic certificate) | `farm_id`, plus `certified_fields[]` | Certificates are issued to the operator (the holding); covered fields are listed by `field_id`, each disclosable. |

Example dataset rows:

| field_id | date | crop | reading | value | unit |
|---|---|---|---|---|---|
| `SI.AFDIS.FIELD.000123` | 2026-05-04 | maize | soil_moisture | 23.4 | % |
| `SI.AFDIS.FIELD.000123` | 2026-05-11 | maize | ndvi | 0.42 | – |
| `SI.AFDIS.FIELD.000124` | 2026-05-18 | wheat | growth_stage | BBCH 37 | – |

Example Bio/Eco certificate EAA (illustrative `vct`):

```json
{
  "vct": "urn:eu:organic:certificate:1",
  "iss": "https://cb.example.si",
  "farm_id": "SI.AFDIS.FARM.000456",
  "certified_fields": ["SI.AFDIS.FIELD.000123", "SI.AFDIS.FIELD.000124"],
  "organic_status": "organic",
  "scope": "crop production",
  "iat": 1777593600,
  "exp": 1809129600,
  "cnf": { "jwk": "<wallet key>" },
  "status": { "status_list": "…" }
}
```

**Verifier join:** the certificate's `farm_id` must equal the presented Digital Farm ID's `farm_id`, and each disclosed certified field must appear in that Digital Farm ID's `fields[]`. A data consumer then requests the datasets for that `field_id` over the connector.
