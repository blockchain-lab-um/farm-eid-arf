# 4. The Digital Farm ID attestation

## 4.1 Nature and category

The Digital Farm ID is a credential holding a **nationally assigned farm identifier in an EU-defined format**, analogous to PID: issued nationally, expressed in a common EU language, verifiable across borders.

| Aspect | Position | Status |
|---|---|---|
| Category | **PubEAA**, issued by an authorised public body under eIDAS Art. 45f / Annex VII | Proposed target |
| Fallback | Plain EAA, only for prototypes not yet qualified | Proposed |
| Format | **SD-JWT VC** (EUDI ARF v3.0.0 common PubEAA format) | Recommended |
| Optional format | ISO mdoc, for offline field inspection | To specify |
| One credential per | Farm = agricultural holding | Agreed |

## 4.2 Claims

| Claim | Meaning | Disclosure |
|---|---|---|
| `vct` | Credential type: `urn:eu:afdis:digital-farm-id:1` | Always |
| `iss` | Issuer identifier (URI of the national agricultural authority) | Always |
| `farm_id` | **The identifier** of the farm (holding), EU-defined format | Always |
| `holding_nr` | National register number of the same holding (e.g. KMG-MID in Slovenia); a reference, never used for identity matching | Selectable |
| `fields[]` | The farm's fields; each element `{ field_id, registry_ref }` | Each element selectable |
| `farmer_binding` | Issuer-attested reference to the holder's PID or EBWOID (`identity_scheme`, `identity_reference`) | Always |
| `iat`, `exp` | Issuance and expiry (NumericDate); annual expiry | Always |
| `cnf` | Holder-binding key of the wallet | Always |
| `status` | Reference to the issuer's status list | Always |

**Keep out of the credential:** relationship credentials, crop type, area, geometry and any other mutable data. They would force reissuance on every crop rotation and belong in national registers or data spaces.

## 4.3 Identifier format

Farm and field identifiers follow a country-prefixed format, in the spirit of PID namespaces:

```text
<country>.AFDIS.<type>.<serial>

SI.AFDIS.FARM.000456     farm (holding) in Slovenia
SI.AFDIS.FIELD.000123    field in Slovenia
```

| Part | Meaning |
|---|---|
| `<country>` | Issuing Member State, ISO 3166-1 alpha-2 |
| `AFDIS` | Scheme namespace, avoiding collisions with other national identifiers |
| `<type>` | `FARM` or `FIELD` |
| `<serial>` | Assigned by the issuer; persistent, never reused; **not** the national holding number |

`holding_nr` carries the national number (e.g. KMG-MID), so `farm_id` stays stable even if the national numbering changes. The format is a proposal ([Annex 5, Q3](../annexes/annex-5-open-questions.md)).

## 4.4 Example payload

Business farmer, SD-JWT VC claim names, before selective-disclosure encoding. Not normative.

```json
{
  "vct": "urn:eu:afdis:digital-farm-id:1",
  "iss": "https://issuer.example.si",
  "farm_id": "SI.AFDIS.FARM.000456",
  "holding_nr": "100234567",
  "farmer_binding": {
    "identity_scheme": "EBWOID",
    "identity_reference": "EXAMPLE-ID"
  },
  "fields": [
    { "field_id": "SI.AFDIS.FIELD.000123", "registry_ref": "si-gerk:1234567" },
    { "field_id": "SI.AFDIS.FIELD.000124", "registry_ref": "si-gerk:1234568" }
  ],
  "iat": 1767225600,
  "exp": 1798761600,
  "cnf": { "jwk": "<wallet key>" },
  "status": { "status_list": { "idx": 412, "uri": "https://status.example.si/digital-farm-id/1" } }
}
```

`registry_ref` uses a **prefixed code** (`si-gerk:`), never a URL ([chapter 6](06-agri-semantics.md)).

## 4.5 Selective disclosure

In SD-JWT VC every selectable claim and every `fields[]` element has its own salted digest. The wallet releases only the disclosures the farmer approves; the verifier checks them against the issuer's signature.

| Always disclosed | Farmer chooses |
|---|---|
| `vct`, `iss`, `iat`, `exp`, `status`, `cnf`, `farm_id`, `farmer_binding` | `holding_nr`, each `fields[]` element |

```mermaid
flowchart LR
    W["Digital Farm ID in the wallet<br/>farm_id · farmer_binding · holding_nr<br/>fields[0] · fields[1] · fields[2]"]
    PA["Paying agency<br/>everything"]
    OC["Organic certifier<br/>farm_id · farmer_binding · fields[1]"]
    DS["Data space<br/>farm_id · farmer_binding"]
    W --> PA
    W --> OC
    W --> DS
```

Optional **decoy digests** can hide how many fields a farm has; whether they are required is a rulebook decision ([Annex 5, Q5 and Q7](../annexes/annex-5-open-questions.md)).

## 4.6 What each element answers

| Element | Question it answers for a verifier |
|---|---|
| Digital Farm ID (signature, `iss`, `vct`) | Is this a valid attestation from an authorised issuer? |
| `farm_id` | Which farm is this about? |
| `holding_nr` | What is this farm in the national register? |
| `fields[]` | Does this field belong to this farm? |
| `farmer_binding` | Who is entitled to this farm? |
| `cnf` | Is the presenter the legitimate holder? |
| Farmer identifier (in PID / EBWOID, not in the Digital Farm ID) | Who is the farmer? |
