# ZCIP-001: Cryptographic agility principles

| Field | Value |
|---|---|
| Status | Draft |
| Category | Architecture |
| Author | ZENDEX (drafting team) |
| Created | 2026-12-15 |

## Abstract

Defines cryptographic agility as an architectural requirement for ZENDEX: cryptographic components have defined interfaces, versioned policies, and documented upgrade paths.

## Motivation

DeFi systems that embed one proof system or algorithm as permanent infrastructure are hard to upgrade when assumptions change. Replacing a component after deployment can silently alter the meaning of existing financial operations.

## Specification

1. Each cryptographic component exposes a versioned interface (the proof-system and verifier package specifications are planned, not yet written).
2. Each component declares its dependencies, security assumptions, and deprecation policy.
3. An upgrade must not change the meaning of an operation that was valid under the previous version, unless the change is explicitly versioned and announced.
4. Upgrades are testable against a fixed set of reference vectors before deployment.

## Security considerations

- A poorly designed interface can make upgrades a new attack surface. Upgrade authority must be specified (a security and migration policy is planned, not yet written).
- Agility increases configuration complexity. Each supported combination must be tested.
- Agility does not remove the need for audits.

## Compatibility

Existing systems that do not expose versioned interfaces would need an adapter or migration. No current deployed system is assumed to meet this proposal.

## Upgrade strategy

Versions are semantic. Deprecated versions have a published sunset date and a migration path.

## References

- NIST Post-Quantum Cryptography project, FIPS 203, 204, and 205 (for post-quantum readiness context).

## Implementation status

Proposed. See [Cryptographic agility](../docs/01-vision/CRYPTOGRAPHIC_AGILITY.md) for background.
