# 1. Introduction

## 1.1 Purpose

This document is the draft Architecture and Reference Framework (ARF) for the **AFDIS Digital Farm ID**. It describes:

- what the Digital Farm ID identifies and what it contains;
- who issues, holds and verifies it, and how they are trusted;
- how it is issued, presented, renewed, reissued and revoked;
- how it relates to other attestations, to agricultural data spaces and to the EUDI ARF.

The Digital Farm ID was earlier called *Farm eID*. It was renamed because "eID" suggested an electronic identification means like PID or EBWOID; the Digital Farm ID is an electronic attestation of attributes about a farm, not an identity of a person or legal entity.

It is intended for the AFDIS partnership, national agricultural authorities, paying agencies, wallet and verifier implementers, and digital-identity experts.

## 1.2 Scope

In scope:

1. The Digital Farm ID as a PubEAA identifying an **agricultural holding** and listing its **fields**.
2. Binding the Digital Farm ID to the holder of the holding and to the holder's wallet.
3. Issuance, presentation, verification, lifecycle and revocation of the Digital Farm ID.
4. The AFDIS governance layer on top of the eIDAS / EUDI trust infrastructure.
5. How agricultural semantics are attached to the credential without weakening privacy.

Out of scope:

- The national agricultural registers themselves (IACS, LPIS, holding registers). The Digital Farm ID references them; it does not replace them.
- Detailed agricultural data such as crops, areas, geometry or sensor readings. These are exchanged through data spaces, not carried in the Digital Farm ID (see [chapter 5](05-architecture.md)).
- The design of EUDI Wallets and European Business Wallets, which is defined elsewhere.

## 1.3 Design principles

1. **Member States stay authoritative.** Digital Farm IDs are issued nationally from national registers; there is no EU master register.
2. **One common language.** AFDIS defines a common data model, identifier format, semantics and verification rules, as the EUDI framework does for PID.
3. **Reuse, do not reinvent.** The Digital Farm ID profiles EUDI formats, protocols and trust services; it adds no parallel cryptographic trust infrastructure.
4. **Minimal, stable content.** The credential holds identifiers, not mutable agricultural data.
5. **Privacy by design.** Selective disclosure per field, no resolvable links in the credential, no public list of farmers or fields.

## 1.4 Relation to other frameworks

| Framework | Relation |
|---|---|
| eIDAS 2.0 (Regulation (EU) 2024/1183) | Legal basis for EUDI Wallets, PID and (Pub)EAAs; PubEAA requirements in Art. 45f and Annex VII |
| EUDI ARF v3.0.0 | Parent framework; this ARF is a sector profile of it ([chapter 10](10-relation-to-eudi-arf.md)) |
| Commission Implementing Regulation (EU) 2024/2977 | PID and EAA issuance to EUDI Wallets |
| European Business Wallet (proposal; Council doc. ST 10346/2026) | Wallet and owner identification (EBWOID) for business farmers; final rules still under negotiation |
| EDIC for Agri-Food (Commission Implementing Decision (EU) 2026/1978) | Interoperable agri-food digital infrastructure context |

## 1.5 Conventions

The key words **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT** and **MAY** in [Annex 2](../annexes/annex-2-high-level-requirements.md) are to be interpreted as described in RFC 2119. Requirement identifiers have the form `DFID-<AREA>-<nnn>`, are stable and are never reused.

Identifiers, URLs and values in examples (for example `SI.AFDIS.FARM.000456`) are **illustrative**.

Decision statuses used throughout:

| Status | Meaning |
|---|---|
| Agreed | Accepted by the AFDIS Digital Farm ID discussion as the working baseline |
| Recommended | Preferred option, to be confirmed |
| Proposed | Put forward for discussion |
| To specify | Direction set, details open |
| Rejected | Considered and not followed; kept for traceability |

## 1.6 Document status and history

| Version | Date | Note |
|---|---|---|
| v0.1-draft | 19 November 2026 | First repository version, based on the AFDIS discussion deck v.04 (first deck version drafted 11 September 2026) |
| v0.2-draft | 9 December 2026 | Renamed *Farm eID* to **Digital Farm ID**; `vct` now `urn:eu:afdis:digital-farm-id:1`; requirement prefix `DFID-` |
