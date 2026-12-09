# 7. Lifecycle

**Rule:** `farm_id` and `field_id` persist; the credential is replaced. Every change of fields, holder, key or validity produces a **new Digital Farm ID version**, and the old version is **revoked immediately**. Verifiers always see the current version. The annual cycle only sets the expiry date.

## 7.1 States

```mermaid
stateDiagram-v2
    [*] --> Valid: issued
    Valid --> Revoked: change of fields / holder / key,\nor invalid register data
    Valid --> Expired: exp reached
    Revoked --> [*]
    Expired --> [*]
    note right of Revoked
        Every revocation for a change
        comes with a valid replacement
    end note
```

## 7.2 Scenarios

| # | Scenario | Before | After | Consequence |
|---|---|---|---|---|
| 1 | **Initial issuance** | Register: holding 100234567, fields 001–003 | v1 valid, fields 001–003 | One Digital Farm ID per holding, fields from the register, bound to the holder's wallet key |
| 2 | **Field added or removed** (lease, purchase, split) | v1 fields 001–003 | v1 revoked · v2 fields 001–004 | New version issued, old one revoked at once |
| 3 | **Field moves between farms** | Farm A v1 (001–003) · Farm B v1 (007) | Farm A v2 (001–002) · Farm B v2 (007, 003) | **Both** farms' Digital Farm IDs are reissued; the field keeps its `field_id` |
| 4 | **Change of holder** (inheritance, sale) | v2 holder X | v2 revoked · v3 holder Y | `farm_id` persists; the credential goes to the new holder's wallet |
| 5 | **Annual renewal** | v1 exp 2027-01-01 | v2 exp 2028-01-01 | Issuer re-checks the register and reissues with a new validity period |
| 6 | **Wallet replacement** | v1 bound to old key | v1 revoked · v2 bound to new key | Same content, new key |

```mermaid
flowchart LR
    V1["v1 · revoked<br/>fields 001–003 · holder X"]
    V2["v2 · revoked<br/>fields 001–004 · holder X"]
    V3["v3 · valid (current)<br/>fields 001–004 · holder Y"]
    V1 -->|field 004 leased in| V2 -->|holder changes| V3
```

## 7.3 Consequences

| What persists | What changes | What it requires |
|---|---|---|
| `farm_id`, as long as the holding exists | The credential version: new signature, `iat`, `exp` | **Issuer:** reissue immediately, revoke the old version, size status lists for frequent changes |
| `field_id`, also when a field moves to another farm | `fields[]` when fields are added, removed or moved | **Wallet:** replace the old version on re-issuance |
| `holding_nr`, the national register reference | `farmer_binding` when the holder changes | **Verifier:** fresh status on every presentation; fail-closed |
| Issuer and trust path | `cnf` when the wallet is replaced; old version's status → revoked | **Relying parties:** store `farm_id` and `field_id`, not credential copies |

Revocation is **per farm**. This is acceptable because a revoked version always comes with a valid replacement.

## 7.4 Revocable, not short-lived

The field list or holder can change before expiry, so the Digital Farm ID is revocable with an annual expiry. EUDI ARF also allows short-lived credentials (≤ 24 h) without status lists as an alternative; that option is not followed here.
