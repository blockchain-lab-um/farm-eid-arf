# 9. Reference workflows

Six reference workflows, with presentation and verification (C) as the central sequence. In the final ARF each workflow gets a sequence diagram, preconditions, normal and alternative flows, errors and postconditions.

| | Workflow | Summary |
|---|---|---|
| **A** | Initial issuance | Farmer authenticates with PID or EBWOID → authority resolves the holding and its fields → issues one Digital Farm ID per holding to the wallet |
| **B** | Multiple farms | One farmer with several holdings, also across Member States: one Digital Farm ID per holding, each with its own validity |
| **C** | Presentation and verification | Relying party requests → wallet presents, disclosing only the fields needed → verifier checks trust, bindings, fields, validity, status |
| **D** | Renewal and reissuance | Expiry or any change to the field list → issuer reassesses → issues a replacement and revokes the old Digital Farm ID |
| **E** | Revocation and field transfer | Holder change, field moved, split or merge → register updated → Digital Farm IDs reissued (both farms when a field moves) |
| **F** | Cross-border verification | Digital Farm ID from Member State A verified in Member State B via issuer recognition and the common profile, without bilateral register links |

## 9.1 Workflow A — initial issuance

```mermaid
sequenceDiagram
    autonumber
    participant F as Farmer
    participant W as EUDI Wallet / EBW
    participant I as Agricultural authority (issuer)
    participant R as National registers
    F->>W: start Digital Farm ID request
    W->>I: authenticate with PID or EBWOID (OpenID4VCI)
    I->>R: resolve holding(s) of this holder and their fields
    R-->>I: holding, holding_nr, fields
    I->>I: build Digital Farm ID per holding (farm_id, fields[], farmer_binding)
    I-->>W: issue Digital Farm ID bound to wallet key (cnf)
    I->>I: register status-list entry
```

## 9.2 Workflow C — presentation and verification

```mermaid
sequenceDiagram
    autonumber
    participant F as Farmer
    participant W as EUDI Wallet / EBW
    participant V as Verifier
    participant T as Trust services
    participant S as Issuer status service
    V->>W: request presentation (OpenID4VP)
    W->>F: ask to authorise release
    F-->>W: approve selected claims and fields
    W->>V: PID or EBWOID + Digital Farm ID with selected fields [+ mandate]
    V->>T: check eIDAS trusted list + AFDIS issuer registry
    V->>S: check Digital Farm ID against a fresh, cached status list
    V->>V: validate signatures, disclosures, wallet key, farmer binding
```

**Accept only if all hold:**

- holder binding proven (`cnf`);
- `farmer_binding` matches the presented PID or EBWOID (combined presentation, EUDI ARF ACP_01–07);
- disclosed fields are signed by the issuer;
- the Digital Farm ID is valid and not revoked;
- the issuer is authorised (eIDAS + AFDIS);
- a fresh status is available — otherwise **reject**.

## 9.3 Workflows D and E — reissuance

```mermaid
sequenceDiagram
    autonumber
    participant R as National registers
    participant I as Issuer
    participant S as Status service
    participant W as Holder wallet
    R->>I: change event (field added, moved, holder change)
    I->>I: build new version for each affected farm
    I->>S: revoke previous version(s)
    I-->>W: issue new version (same farm_id)
    Note over I,W: When a field moves, both farms' holders receive new versions
```

## 9.4 Proof of concept

One natural-person farmer (PID) and one business farmer (EBWOID), each with a multi-field Digital Farm ID, through workflows A–F.
