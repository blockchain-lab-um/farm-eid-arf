# Annex 2 — High-level requirements

!!! note "Draft"
    These requirements derive from the design positions in the main document. They are proposals for discussion. Identifiers are stable and are never reused.

## A2.1 Attestation content (DFID-ATT)

| ID | Requirement |
|---|---|
| DFID-ATT-001 | A Digital Farm ID SHALL identify exactly one agricultural holding through `farm_id`. |
| DFID-ATT-002 | A Digital Farm ID SHALL list the holding's fields in `fields[]`, each element containing `field_id` and `registry_ref`. |
| DFID-ATT-003 | A Digital Farm ID SHALL NOT contain crop type, area, geometry or other mutable agricultural data. |
| DFID-ATT-004 | A Digital Farm ID SHALL contain `farmer_binding` identifying the holder's identity scheme (PID or EBWOID) and reference. |
| DFID-ATT-005 | A Digital Farm ID SHALL use `vct` = `urn:eu:afdis:digital-farm-id:<version>`. |
| DFID-ATT-006 | `farm_id` and `field_id` SHALL follow the format `<country>.AFDIS.<type>.<serial>`, SHALL be persistent and SHALL NOT be reassigned. |
| DFID-ATT-007 | Claim values SHALL NOT contain URLs; references to national records SHALL use prefixed codes. |
| DFID-ATT-008 | A Digital Farm ID SHALL NOT contain an `@context` claim or lists of external links. |

## A2.2 Format and disclosure (DFID-FMT)

| ID | Requirement |
|---|---|
| DFID-FMT-001 | The Digital Farm ID SHALL be issued in SD-JWT VC format. |
| DFID-FMT-002 | Each `fields[]` element and `holding_nr` SHALL be selectively disclosable. |
| DFID-FMT-003 | `vct`, `iss`, `iat`, `exp`, `status`, `cnf`, `farm_id` and `farmer_binding` SHALL always be disclosed. |
| DFID-FMT-004 | The Digital Farm ID MAY additionally be issued in ISO mdoc format for offline inspection. |

## A2.3 Issuance (DFID-ISS)

| ID | Requirement |
|---|---|
| DFID-ISS-001 | The issuer SHALL be authorised under the AFDIS scheme and recognised as PubEAA provider. |
| DFID-ISS-002 | The issuer SHALL authenticate the holder with PID or EBWOID before issuance. |
| DFID-ISS-003 | The issuer SHALL derive the holding, its fields and its holder from the national authentic sources. |
| DFID-ISS-004 | The issuer SHALL issue one Digital Farm ID per holding to the holder's wallet and bind it to a wallet key (`cnf`). |

## A2.4 Lifecycle and revocation (DFID-LCM, DFID-REV)

| ID | Requirement |
|---|---|
| DFID-LCM-001 | Any change to the field list, the holder or the wallet key SHALL result in a new Digital Farm ID version with the same `farm_id`. |
| DFID-LCM-002 | When a field moves between holdings, the issuer SHALL reissue the Digital Farm IDs of both holdings. |
| DFID-LCM-003 | The issuer SHALL revoke the previous version immediately when issuing a replacement. |
| DFID-LCM-004 | A Digital Farm ID SHALL expire at the latest one year after issuance. |
| DFID-REV-001 | A verifier SHALL check the status of every Digital Farm ID on every presentation using a cached, authenticated status list, and SHALL reject the presentation if no sufficiently fresh status is available. |
| DFID-REV-002 | Status lists SHALL be issuer-managed and SHALL follow the common EUDI-compatible status list format. |
| DFID-REV-003 | No public, searchable list of farmers or fields SHALL be published. |

## A2.5 Verification (DFID-VER)

| ID | Requirement |
|---|---|
| DFID-VER-001 | A verifier SHALL check issuer authorisation against the eIDAS trusted lists and the AFDIS issuer registry. |
| DFID-VER-002 | A verifier SHALL verify holder binding (`cnf`). |
| DFID-VER-003 | A verifier SHALL match `farmer_binding` with the presented PID or EBWOID in a combined presentation. |
| DFID-VER-004 | A verifier SHALL verify every disclosed `fields[]` element against the issuer's signature. |
| DFID-VER-005 | When another EAA references `farm_id` or `field_id`, the verifier SHALL check that the referenced farm matches the presented Digital Farm ID and that referenced fields appear in its `fields[]`. |

## A2.6 Semantics (DFID-SEM)

| ID | Requirement |
|---|---|
| DFID-SEM-001 | The AFDIS catalogue SHALL publish, per `vct` version, the rulebook, type metadata, JSON Schema, JSON-LD context and vocabulary, each with an integrity hash. |
| DFID-SEM-002 | Verifiers SHALL NOT fetch semantic or schema resources at presentation time; they SHALL use cached, integrity-checked copies. |
| DFID-SEM-003 | Mappings to external agricultural vocabularies SHALL be maintained in the AFDIS vocabulary, not in credentials. |
