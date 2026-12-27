# Architecture overview

ZENDEX puts an AMM, a limit order book and liquidity positions behind one shielded vault. This page explains how the parts fit together.

```mermaid
flowchart TB
    subgraph client["Your browser"]
        K["Zendex Key and note secrets"] --> N["Noir circuits<br/>Barretenberg prover"]
    end
    N -->|"proofs + public inputs"| R["Relayer"]
    W["Your wallet"] -->|"deposit"| VM
    R --> VM["ZendexVaultManager"]
    R --> AM["ZendexAmmManager"]
    R --> OM["ZendexOrderBookManager"]
    VM & AM & OM --> H["ZendexVerifierHub<br/>12 verifiers"]
    VM & AM & OM --> T["TreeOperator<br/>commitments, nullifiers, orders"]
    VM --> V["ZendexVault<br/>token custody"]
    AM --> RT["Router and pools"]
    RT -->|"protocol fees"| F["RewardsEngine"]
```

## Components

| Component | Responsibility |
|---|---|
| `ZendexVaultManager` | Deposit, withdraw, split and join notes |
| `ZendexAmmManager` | Private swaps and liquidity. See [Private AMM](PRIVATE_ZK_AMM.md) |
| `ZendexOrderBookManager` | Limit order lifecycle. See [Order book](PRIVATE_ORDER_BOOK.md) |
| `ZendexVault` | Holds deposited tokens |
| `TreeOperator` | Merkle tree of commitments, spent nullifiers and order states |
| `ZendexVerifierHub` | Maps each proof type to its verifier. See [Proof system](PROOF_SYSTEM.md) |
| `ZendexRouter`, factory, pairs | Constant-product pools |
| `RewardsEngine`, `ZendexStaking`, `BoostManager` | Fees, `ZKZ` staking and boosts. See [Fee engine](../03-economics/FEE_ENGINE.md) |

## The life of a note

A note is a private balance: a token, an amount and a secret. Only its commitment goes on-chain.

```mermaid
stateDiagram-v2
    [*] --> Active: deposit
    Active --> Spent: swap, order, split, join, withdraw
    Spent --> Active: new note created
    Spent --> [*]: tokens withdrawn
```

A note is always spent whole. To use part of one, split it first.

## The privacy boundary

| Designed to stay private | Always public |
|---|---|
| Price, size and direction of resting orders | Deposit and withdrawal amounts |
| Which note an action spends | Pool reserves, and each change to them |
| Who owns a liquidity position | Proofs, commitments and nullifiers |
| The wallet behind a relayed action | The wallet that makes a deposit |

Privacy also depends on how you use it. Withdrawing the exact amount you just deposited, for example, can link the two.

## What anyone can verify

- That every accepted action passed its verifier.
- That a nullifier is used only once.
- Which roots, commitments and pool reserves existed, and when.
- The token balances held by the vault and the pools.

## The relayer

A relayer submits private actions, so your wallet doesn't appear as the sender. Deposits come from your wallet.

The relayer can't redirect a withdrawal, because the recipient is a public input of the proof. It can delay or refuse a request.

## Trust assumptions

Proofs remove some trust, but not all of it:

1. **Upgrade authority.** Several contracts are upgradeable by an admin role, which could change their logic. The vault and the tree are not.
2. **Verifier registry.** Whoever controls it decides which verifiers are accepted.
3. **Order operator.** Matching depends on an operator. See [Order book](PRIVATE_ORDER_BOOK.md#operator-trust).
4. **Relayer.** Private actions depend on it being available.
5. **Your browser.** Note secrets are stored there. If you lose them, you lose access to the notes.
6. **Circuits and libraries.** Soundness depends on the ZENDEX circuits, Noir and Barretenberg.
