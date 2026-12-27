# ZCIP-000: Process

| Field | Value |
|---|---|
| Status | Draft |
| Category | Process |
| Created | 2026-12-27 |

A ZENDEX Cryptographic Improvement Proposal (ZCIP) is the public record of a design change: what changes, why, and what could go wrong.

## When to write one

Write a ZCIP to change a circuit, proof system, verifier interface, commitment format, privacy guarantee, trusted role or fee rule. Typos, documentation fixes and refactors don't need one.

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Review
    Review --> Accepted
    Review --> Rejected
    Draft --> Withdrawn
    Review --> Withdrawn
    Accepted --> Implemented
```

| Status | Meaning |
|---|---|
| Draft | Open for early feedback |
| Review | Complete and ready for technical review |
| Accepted | Approved, not yet released |
| Implemented | Released, with a link |
| Rejected | Declined, with the reason recorded |
| Withdrawn | Stopped by its author |

## How to submit

1. Discuss the idea in an issue using the ZCIP template.
2. Copy [ZCIP-template.md](ZCIP-template.md) to `governance/ZCIP-NNN-short-title.md`. Use the next free number.
3. Open a pull request. Maintainers move it to Review once every section is filled in.

Maintainers currently decide on acceptance and must record their reasons in the pull request. ZCIPs are not a token vote.

## Index

| Number | Title | Status |
|---|---|---|
| 000 | Process | Draft |
| 001 | [Cryptographic agility principles](ZCIP-001-cryptographic-agility-principles.md) | Draft |
