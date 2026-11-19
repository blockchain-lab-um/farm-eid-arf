# Annex 2 — High-level requirements

!!! note "Draft"
    These requirements derive from the design positions in the main document. They are proposals for discussion. Identifiers are stable and are never reused.

## A2.1 Attestation content (FEID-ATT)

| ID | Requirement |
|---|---|
| FEID-ATT-001 | A Farm eID SHALL identify exactly one agricultural holding through `farm_id`. |
| FEID-ATT-002 | A Farm eID SHALL list the holding's fields in `fields[]`, each element containing `field_id` and `registry_ref`. |
| FEID-ATT-003 | A Farm eID SHALL NOT contain crop type, area, geometry or other mutable agricultural data. |
| FEID-ATT-004 | A Farm eID SHALL contain `farmer_binding` identifying the holder's identity scheme (PID or EBWOID) and reference. |
| FEID-ATT-005 | A Farm eID SHALL use `vct` = `urn:eu:afdis:farm-eid:<version>`. |
| FEID-ATT-006 | `farm_id` and `field_id` SHALL follow the format `<country>.AFDIS.<type>.<serial>`, SHALL be persistent and SHALL NOT be reassigned. |
| FEID-ATT-007 | Claim values SHALL NOT contain URLs; references to national records SHALL use prefixed codes. |
| FEID-ATT-008 | A Farm eID SHALL NOT contain an `@context` claim or lists of external links. |

## A2.2 Format and disclosure (FEID-FMT)

| ID | Requirement |
|---|---|
| FEID-FMT-001 | The Farm eID SHALL be issued in SD-JWT VC format. |
| FEID-FMT-002 | Each `fields[]` element and `holding_nr` SHALL be selectively disclosable. |
| FEID-FMT-003 | `vct`, `iss`, `iat`, `exp`, `status`, `cnf`, `farm_id` and `farmer_binding` SHALL always be disclosed. |
| FEID-FMT-004 | The Farm eID MAY additionally be issued in ISO mdoc format for offline inspection. |

## A2.3 Issuance (FEID-ISS)

| ID | Requirement |
|---|---|
| FEID-ISS-001 | The issuer SHALL be authorised under the AFDIS scheme and recognised as PubEAA provider. |
| FEID-ISS-002 | The issuer SHALL authenticate the holder with PID or EBWOID before issuance. |
| FEID-ISS-003 | The issuer SHALL derive the holding, its fields and its holder from the national authentic sources. |
| FEID-ISS-004 | The issuer SHALL issue one Farm eID per holding to the holder's wallet and bind it to a wallet key (`cnf`). |

## A2.4 Lifecycle and revocation (FEID-LCM, FEID-REV)

| ID | Requirement |
|---|---|
| FEID-LCM-001 | Any change to the field list, the holder or the wallet key SHALL result in a new Farm eID version with the same `farm_id`. |
| FEID-LCM-002 | When a field moves between holdings, the issuer SHALL reissue the Farm eIDs of both holdings. |
| FEID-LCM-003 | The issuer SHALL revoke the previous version immediately when issuing a replacement. |
| FEID-LCM-004 | A Farm eID SHALL expire at the latest one year after issuance. |
| FEID-REV-001 | A verifier SHALL check the status of every Farm eID on every presentation using a cached, authenticated status list, and SHALL reject the presentation if no sufficiently fresh status is available. |
| FEID-REV-002 | Status lists SHALL be issuer-managed and SHALL follow the common EUDI-compatible status list format. |
| FEID-REV-003 | No public, searchable list of farmers or fields SHALL be published. |

## A2.5 Verification (FEID-VER)

| ID | Requirement |
|---|---|
| FEID-VER-001 | A verifier SHALL check issuer authorisation against the eIDAS trusted lists and the AFDIS issuer registry. |
| FEID-VER-002 | A verifier SHALL verify holder binding (`cnf`). |
| FEID-VER-003 | A verifier SHALL match `farmer_binding` with the presented PID or EBWOID in a combined presentation. |
| FEID-VER-004 | A verifier SHALL verify every disclosed `fields[]` element against the issuer's signature. |
| FEID-VER-005 | When another EAA references `farm_id` or `field_id`, the verifier SHALL check that the referenced farm matches the presented Farm eID and that referenced fields appear in its `fields[]`. |

## A2.6 Semantics (FEID-SEM)

| ID | Requirement |
|---|---|
| FEID-SEM-001 | The AFDIS catalogue SHALL publish, per `vct` version, the rulebook, type metadata, JSON Schema, JSON-LD context and vocabulary, each with an integrity hash. |
| FEID-SEM-002 | Verifiers SHALL NOT fetch semantic or schema resources at presentation time; they SHALL use cached, integrity-checked copies. |
| FEID-SEM-003 | Mappings to external agricultural vocabularies SHALL be maintained in the AFDIS vocabulary, not in credentials. |
