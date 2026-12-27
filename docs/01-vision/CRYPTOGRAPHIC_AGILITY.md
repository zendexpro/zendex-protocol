# Cryptographic agility

Proof systems get faster, cheaper and sometimes broken. An exchange that hard-codes one has to migrate its users to change it. ZENDEX puts verification behind an interface instead.

## How it works

The managers don't call a verifier directly. They ask `ZendexVerifierHub` for the current verifier of a given type, then call it:

```solidity
IVerifier(verifierHub.getVerifier(verifierType)).verify(proof, publicInputs)
```

Any verifier with the same interface and public inputs can take its place without changing the vault, the pools or the tree.

## What agility does not cover

| Component | Replaceable through the hub? |
|---|---|
| Circuit logic, with the same public inputs | Yes |
| Proof system, with a compatible verifier | Yes |
| Poseidon commitments already in the tree | No. Existing notes would need a migration |
| Note key scheme | No. It would need new circuits and a migration |

## The trade-off

Whoever can replace a verifier can change what counts as valid. Agility therefore adds a trusted role, and how that role is controlled matters as much as the cryptography. See [trust assumptions](../02-architecture/OVERVIEW.md#trust-assumptions).

Future verifier changes should be proposed as a [ZCIP](../../governance/ZCIP-000-process.md) and state how existing notes keep their meaning.

## Post-quantum readiness

The stack relies on elliptic-curve cryptography and is **not** quantum-resistant. Post-quantum proof systems change proof size, gas cost and circuit design, so this is a migration to plan rather than a setting to switch.
