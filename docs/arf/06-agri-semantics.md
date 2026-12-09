# 6. Agricultural semantics

Agricultural partners need references to the vocabularies and schemas of the agri ecosystem. JSON-LD provides these through `@context`; SD-JWT VC is plain JSON. Putting resolvable links inside a credential, however, creates problems:

- **phone-home:** the host of a link learns of every verification that resolves it;
- **integrity:** fetching a context or schema at verification time can be tampered with;
- **correlation:** extra stable links act as tracking handles across presentations;
- **churn:** changing links force credential reissuance.

This ARF therefore attaches **meaning to the credential type, not to each credential**.

## 6.1 Rules

1. **In the credential:** opaque identifiers and **prefixed codes** only (`registry_ref: "si-gerk:1234567"`), never URLs. No `@context` claim, no `see_also` link lists.
2. **Credential → semantics only via `vct`.** The non-resolvable URN `urn:eu:afdis:digital-farm-id:1` keys an entry in the **AFDIS catalogue**, which publishes per `vct` version a hash-pinned package:
    - attestation rulebook ([Annex 3](../annexes/annex-3-attestation-rulebook.md)),
    - SD-JWT VC type metadata,
    - JSON Schema,
    - AFDIS JSON-LD context,
    - AFDIS vocabulary.
3. Verifiers **download and cache the package in advance**, like trusted lists. Nothing is fetched at presentation time.
4. **Ecosystem links live in the AFDIS vocabulary and context:** mappings to AGROVOC, INSPIRE / LPIS, FIWARE AgriFood smart data models, SAREF4AGRI, DCAT-AP and others, and resolution of code prefixes such as `si-gerk:`. They are maintained by AFDIS governance; a new mapping is a new context version, not a reissued credential.
5. **Verifiers that want linked data** verify the SD-JWT VC, then apply the cached AFDIS context to the disclosed claims (JSON-LD 1.1 can interpret plain JSON with an externally supplied context). Hidden claims stay hidden.
6. **Detailed agricultural data** moves connector to connector under contract ([chapter 5.3](05-architecture.md#53-credentials-versus-datasets)).

```mermaid
flowchart LR
    C["Digital Farm ID (SD-JWT VC)<br/>vct · farm_id · field_id<br/>registry_ref: si-gerk:…"]
    K["AFDIS catalogue, per vct version<br/>rulebook · type metadata · JSON Schema<br/>JSON-LD context · vocabulary<br/>(sha-256 pinned)"]
    E["Agri ecosystem vocabularies<br/>AGROVOC · INSPIRE/LPIS · FIWARE<br/>SAREF4AGRI · DCAT-AP"]
    C -->|via vct| K
    K -->|maps to| E
```

!!! danger "Not allowed"
    URLs as claim values · fetching a context or schema at presentation time · `@context` inside the credential · `see_also` link lists.

## 6.2 Considered alternative

**W3C VC Data Model 2.0 with JSON-LD, secured with SD-JWT** (VC-JOSE-COSE) would carry JSON-LD inside the credential. It is not a PubEAA common format in EUDI ARF v3.0.0, so it could only serve a non-qualified EAA option. Rejected for the Digital Farm ID ([Annex 4](../annexes/annex-4-decision-register.md)).

## 6.3 Open points

- Who hosts and governs the AFDIS catalogue.
- The registry of code prefixes (`si-gerk:` …).
- Whether integrity hashes live in the type metadata, the rulebook, or both, and whether SD-JWT VC type metadata may carry an extension member pointing to the JSON-LD context.
