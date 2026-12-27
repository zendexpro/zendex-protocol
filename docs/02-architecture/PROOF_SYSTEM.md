# Proof system

Every private action comes with proofs that the contracts check before anything changes.

| Part | Technology |
|---|---|
| Circuit language | [Noir](https://noir-lang.org) |
| Prover | [Barretenberg](https://github.com/AztecProtocol/aztec-packages/tree/next/barretenberg), running in your browser |
| Hash | Poseidon |
| Curve | BN254 |

## Commitments and nullifiers

A commitment records a note without revealing it:

```
commitment = Poseidon(asset_id, amount, Poseidon(blinding, pk_x, pk_y))
```

A nullifier marks it spent:

```
nullifier = Poseidon(Poseidon(blinding), pk_x, pk_y)
```

The contract rejects a nullifier it has already seen, which prevents double-spending.

## Two proofs per action

```mermaid
flowchart LR
    I["Inclusion proof<br/>this note is in the tree"] --- G(("same tag"))
    G --- A["Action proof<br/>this action is allowed"]
    I --> C{"Contract checks"}
    A --> C
    C -->|"valid"| S["State changes"]
    C -->|"invalid"| X["Revert"]
```

Both proofs expose the same tag, `Poseidon(epoch_id, commitment, salt)`. This shows that they concern the same note.

Before changing any state, the vault manager checks that:

1. each public input is a canonical field element,
2. both proofs verify,
3. the tags match,
4. the nullifier is unused,
5. the tree depth and historical root are correct.

## Circuits

Each kind of action has its own verifier, 12 in total.

| Verifier | Proves |
|---|---|
| Deposit | The commitment matches the deposited token and amount |
| Inclusion | A commitment exists in the tree at a given epoch |
| Withdrawal | Ownership, amount and recipient |
| Split | One note becomes two of equal total value |
| Join | Two notes become one of equal total value |
| Add liquidity | A valid contribution to a pool |
| Remove liquidity | Ownership of a position and its outputs |
| Swap | Pricing, slippage and the output note |
| Create order | A well-formed order commitment |
| Match orders | Compatible orders and correct outputs |
| Request cancel order | The owner's authorization |
| Cancel order | A correct refund note |

## The commitment tree

Commitments live in an append-only Merkle tree. Each insertion starts a new epoch, and an inclusion proof refers to the tree as it stood at a given epoch.

The more commitments a tree holds, the larger the crowd each note belongs to.
