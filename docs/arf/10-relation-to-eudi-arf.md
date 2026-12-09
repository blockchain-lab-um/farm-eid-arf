# 10. Relation to the EUDI ARF

The Digital Farm ID ARF is a **sector-specific profile of EUDI ARF v3.0.0 and eIDAS 2.0**. Every divergence from the EUDI ARF is documented with its rationale and interoperability impact.

| | What |
|---|---|
| **Inherits** | Roles (provider, wallet, relying party), trust model (trusted lists), wallet protocols (OpenID4VCI, OpenID4VP), holder binding, combined presentation |
| **Profiles** | PubEAA rulebook format, SD-JWT VC claims and disclosure rules, status lists, type metadata |
| **Adds** | Farm and field identity (`farm_id`, `fields[]`), the issuer-attested `farmer_binding`, AFDIS issuer authorisation, the AFDIS catalogue for agricultural semantics |

## 10.1 Analogy with PID

| Aspect | PID | Digital Farm ID |
|---|---|---|
| Issuance | National PID provider | National agricultural authority |
| Common expression | EU-defined PID rulebook and namespace (`eu.europa.ec.eudi.pid.1`, national extensions) | AFDIS rulebook, `vct = urn:eu:afdis:digital-farm-id:1`, country-prefixed `farm_id` |
| Register | No EU master register | No EU master register; data stays in national registers |
| Verification | Cross-border via trusted lists | Cross-border via trusted lists + AFDIS registry |

## 10.2 Formats considered

| Format | Role |
|---|---|
| SD-JWT VC | **Primary** Digital Farm ID format (PubEAA common format) |
| ISO mdoc | Optional, offline field inspection (PubEAA common format) |
| W3C VC / JSON-LD | Not a PubEAA common format; non-qualified EAA option only |

## 10.3 Wallet types

The Digital Farm ID is held in an **EUDI Wallet** (natural-person holder) or a **European Business Wallet** (business holder). The EBW representation and presentation rules must be checked against the Business Wallet regulation once adopted ([Annex 5, Q13](../annexes/annex-5-open-questions.md)).
