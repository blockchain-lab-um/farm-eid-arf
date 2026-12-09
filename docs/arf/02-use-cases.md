# 2. Use cases

National use cases reduce paperwork; EU use cases enable recognition across borders. In all of them, cases about a **farm or field** read the Digital Farm ID (disclosing only the fields needed), and cases about the **farmer** read PID or EBWOID, joined through the issuer-attested `farmer_binding`.

## 2.1 National level — remove repeated proof

| Use case | What the Digital Farm ID provides |
|---|---|
| **Subsidy administration** | The farmer authenticates once; paying agency, parcel and inspection systems recognise the holding and its fields. |
| **Inspection and control** | An inspected field is linked to a verified Digital Farm ID; the farmer presents credentials instead of paper files. |
| **Register interoperability** | Stable farm and field keys across agricultural, land, animal and environmental registers, without merging the registers. |
| **Delegation to advisors** | An accountant or advisory service acts for the farm under an explicit, revocable mandate. |

## 2.2 EU level — make farms and fields resolvable across borders

| Use case | What the Digital Farm ID provides |
|---|---|
| **Cross-border recognition** | A farm and its fields identified once in one Member State are verifiable in another without bilateral arrangements. |
| **Agri-food data spaces** | Membership and data-sharing credentials attach to a stably identified farm, field and farmer. |
| **Supply-chain traceability** | "Produced on field X" becomes a verifiable statement rather than an unresolvable text field. |
| **Certification** | Certificates such as organic (Bio/Eco) certificates reference `farm_id` and the certified `field_id`s, which a verifier checks against the Digital Farm ID. |
| **Sustainability reporting** | Field-level data supports reporting obligations. Reporting itself remains at the level of the reporting entity. |

## 2.3 Selective disclosure in use

The same Digital Farm ID is presented differently to different verifiers ([chapter 4.5](04-digital-farm-id-attestation.md#45-selective-disclosure)):

| Verifier | Sees | Hidden |
|---|---|---|
| Paying agency (CAP aid application) | `farm_id`, `farmer_binding`, `holding_nr`, all fields | — |
| Organic certifier | `farm_id`, `farmer_binding`, the one certified field | `holding_nr`, other fields |
| Data space onboarding | `farm_id`, `farmer_binding` | `holding_nr`, all fields |
