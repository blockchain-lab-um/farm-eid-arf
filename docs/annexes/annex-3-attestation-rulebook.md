# Annex 3 — Digital Farm ID attestation rulebook (draft)

This annex follows the structure of EUDI attestation rulebooks. It is a first draft for discussion.

## A3.1 General

| Item | Value |
|---|---|
| Attestation name | AFDIS Digital Farm ID |
| Version | 1 (draft) |
| Category | PubEAA (plain EAA for prototypes only) |
| Format | SD-JWT VC |
| `vct` | `urn:eu:afdis:digital-farm-id:1` |
| Issuer | National agricultural authority authorised under the AFDIS scheme |
| Holder | Holder of the agricultural holding (EUDI Wallet or EBW) |
| Validity | At most one year; reissued on any change |
| Revocation | Issuer-managed status list, checked on every presentation |

## A3.2 Claims

| Claim | Type | Required | Selectively disclosable | Description |
|---|---|---|---|---|
| `vct` | string | yes | no | Credential type |
| `iss` | string (URI) | yes | no | Issuer identifier |
| `iat` | NumericDate | yes | no | Issuance time |
| `exp` | NumericDate | yes | no | Expiry time |
| `cnf` | object | yes | no | Holder-binding key |
| `status` | object | yes | no | Status-list reference |
| `farm_id` | string | yes | no | Farm identifier, `<country>.AFDIS.FARM.<serial>` |
| `holding_nr` | string | yes | yes | National holding register number |
| `farmer_binding.identity_scheme` | string | yes | no | `PID` or `EBWOID` |
| `farmer_binding.identity_reference` | string | see A3.4 | no | Reference to the holder's identity |
| `fields` | array | yes | each element | Fields of the holding |
| `fields[].field_id` | string | yes | (with element) | `<country>.AFDIS.FIELD.<serial>` |
| `fields[].registry_ref` | string | yes | (with element) | Prefixed national code, e.g. `si-gerk:1234567` |

## A3.3 Identifier rules

- Country prefix: ISO 3166-1 alpha-2 of the issuing Member State.
- Scheme namespace: `AFDIS`.
- Type: `FARM` or `FIELD`.
- Serial: assigned by the issuer; persistent; never reused; independent of national register numbers.
- A field keeps its `field_id` when it moves to another holding.

## A3.4 Farmer binding

- **Business holder:** `identity_scheme = "EBWOID"`, `identity_reference` = the EBWOID identifier (EUID where applicable). Mandatory, because an EBW may be used by several natural persons.
- **Natural-person holder:** `identity_scheme = "PID"`. Whether an `identity_reference` is included, and what it contains, is open. A proposal under discussion is to omit it and rely on a combined presentation of PID and Digital Farm ID from the same wallet, so that national personal identifiers are not embedded in the Digital Farm ID.

## A3.5 Disclosure rules

| Always disclosed | Selectively disclosable |
|---|---|
| `vct`, `iss`, `iat`, `exp`, `status`, `cnf`, `farm_id`, `farmer_binding` | `holding_nr`; each `fields[]` element |

Decoy digests for `fields[]`: to be decided.

## A3.6 Semantics

The JSON-LD context and vocabulary for this `vct` version are published in the AFDIS catalogue with integrity hashes and are applied by verifiers to disclosed claims only. The credential contains no `@context` and no URLs.

## A3.7 Example

See [chapter 4.4](../arf/04-digital-farm-id-attestation.md#44-example-payload).
