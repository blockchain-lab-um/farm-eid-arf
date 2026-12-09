# Annex 1 — Glossary

| Term | Definition |
|---|---|
| **AFDIS** | The partnership and scheme under which the Digital Farm ID is defined and governed. |
| **AFDIS catalogue** | Published, hash-pinned package per `vct` version: rulebook, type metadata, JSON Schema, JSON-LD context, vocabulary. |
| **AFDIS issuer registry** | List of issuers authorised under the AFDIS scheme to issue Digital Farm IDs. |
| **Agricultural holding** | The legal and administrative unit of a farm, registered in the national holding register (e.g. KMG-MID in Slovenia). In this ARF, *farm* = *agricultural holding*. |
| **CAP** | Common Agricultural Policy of the EU. |
| **`cnf`** | Confirmation claim carrying the wallet key to which the credential is bound (holder binding). |
| **Combined presentation** | Presentation of several attestations from the same wallet so the verifier can link them (EUDI ARF ACP_01–07). |
| **EAA** | Electronic attestation of attributes (eIDAS 2.0). |
| **EBW** | European Business Wallet. |
| **EBWOID** | European Business Wallet owner identification data. |
| **EUDI ARF** | Architecture and Reference Framework of the European Digital Identity Wallet. |
| **EUDI Wallet** | European Digital Identity Wallet. |
| **Digital Farm ID** | PubEAA identifying an agricultural holding and listing its fields, as defined in this ARF. Formerly called *Farm eID*. |
| **`farm_id`** | EU-format identifier of a farm, e.g. `SI.AFDIS.FARM.000456`. |
| **`farmer_binding`** | Issuer-attested reference from the Digital Farm ID to the holder's PID or EBWOID (identity binding). |
| **Field** | An agricultural parcel or unit managed by a holding; its canonical definition is open (Annex 5, Q2). |
| **`field_id`** | EU-format identifier of a field, e.g. `SI.AFDIS.FIELD.000123`. |
| **GERK** | Slovenian graphical unit of agricultural land use, used here as an example of a national field reference. |
| **`holding_nr`** | National register number of the holding; a reference, never used for identity matching. |
| **Holder** | The holder of the agricultural holding, natural person or business, to whom the Digital Farm ID is issued. |
| **Holder binding** | Proof at presentation that the presenter controls the wallet key in `cnf`. |
| **IACS** | Integrated Administration and Control System of the CAP. |
| **Identity binding** | Issuer's statement at issuance of which holder the farm belongs to (`farmer_binding`). |
| **LPIS** | Land Parcel Identification System. |
| **PID** | Person identification data issued to the EUDI Wallet. |
| **PubEAA** | Electronic attestation of attributes issued by or on behalf of a public sector body responsible for an authentic source (eIDAS Art. 45f). |
| **`registry_ref`** | Prefixed code referencing a national field record, e.g. `si-gerk:1234567`. |
| **SD-JWT VC** | Selective Disclosure JWT Verifiable Credential format. |
| **Status list** | Issuer-published list indicating whether a credential is revoked. |
| **`vct`** | SD-JWT VC credential type identifier; for the Digital Farm ID `urn:eu:afdis:digital-farm-id:1`. |
