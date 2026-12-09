# Annex 5 — Open questions

Raised in the AFDIS Digital Farm ID discussion; to be settled before drafting the normative ARF.

## Identity and data model

| # | Topic | Question |
|---|---|---|
| Q1 | **Farmer legal form** | Is the farmer always a business (EBW, EBWOID) in every Member State, or may a natural person also hold a Digital Farm ID in the EUDI Wallet (PID)? |
| Q2 | **Canonical field** | LPIS reference parcel, declared field or another unit? Two crops on one parcel; split and merge rules. |
| Q3 | **Identifier scheme** | Confirm `<country>.AFDIS.<type>.<serial>` for `farm_id` and `field_id`: uniqueness, persistence, no reuse. Who owns the `vct` namespace? Who hosts and governs the AFDIS catalogue and the code-prefix registry (`si-gerk:` …)? Where do integrity hashes live (type metadata, rulebook or both)? |
| Q4 | **Farmer binding** | Holder only, members via mandate? What does `farmer_binding` contain for natural persons without a persistent PID identifier? Is combined presentation supported by EUDI Wallets in practice and accepted by paying agencies? |
| Q5 | **Credential profile** | Claim names, JSON-LD to SD-JWT VC mapping, versioning, field-array disclosure and decoys; ISO mdoc for offline inspection? |
| Q6 | **Wallet replacement** | How is a Digital Farm ID reissued to a new wallet key or wallet provider? |
| Q7 | **Privacy** | Field lists are commercially sensitive: per-field disclosure, hidden-field count, correlation, status-check privacy. |

## Trust, governance and lifecycle

| # | Topic | Question |
|---|---|---|
| Q8 | **Field and holder changes** | Every change reissues the Digital Farm ID: how fast, and what load on issuers and status lists? |
| Q9 | **PubEAA qualification** | How do agricultural authorities meet eIDAS Art. 45f: conformity assessment, Member State notification? |
| Q10 | **Scheme governance** | DG AGRI's legal role; who approves or withdraws issuers; how schema changes are approved. |
| Q11 | **Status infrastructure** | Status lists per Member State or central; maximum status age; fail-closed policy. |
| Q12 | **Delegation** | May advisors or holding members present Digital Farm IDs on the holder's behalf, and under which mandate? |
| Q13 | **EBW alignment** | Final EBW credential representation and presentation rules once the regulation is adopted. |

**Proposed next step:** settle these with AFDIS, national agricultural authorities and digital-identity experts.
