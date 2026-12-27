# Glossary

**Action proof.** Proof that a swap, order, split, join or withdrawal follows the rules.

**AMM.** Automated market maker. Prices trades from pool reserves.

**Barretenberg.** Aztec's proving library. It generates ZENDEX proofs in the browser.

**Basis point (bps).** One hundredth of a percent. 100 bps is 1%.

**Commitment.** A hash that fixes a value without revealing it. Each note has one on-chain.

**Cryptographic agility.** The ability to replace cryptographic components through defined interfaces.

**Dust address.** A normal address derived from your Zendex Key. Withdrawals and leftover amounts go there.

**Epoch.** A version of the commitment tree. It advances with each insertion.

**Inclusion proof.** Proof that a commitment exists in the tree at a given epoch.

**Merkle tree.** A structure that proves an item belongs to a large set using a short path.

**Noir.** The language ZENDEX circuits are written in.

**Note.** A private balance: a token, an amount and a secret. Always spent whole.

**Nullifier.** A one-time value published when a note is spent. It prevents double-spending.

**Operator.** The role that matches limit orders and submits match proofs.

**Poseidon.** A hash function that is efficient inside zero-knowledge circuits.

**Relayer.** The service that submits private actions, so your wallet isn't the sender.

**Shielded LP position.** A pool share recorded as a commitment, not a token balance.

**Spot commitment.** The on-chain hash of a resting limit order.

**TEE.** Trusted execution environment. Hardware that isolates code and data while they are in use.

**UUPS.** A proxy pattern that lets a contract's logic be upgraded at a fixed address.

**ZCIP.** ZENDEX Cryptographic Improvement Proposal. See [the process](../../governance/ZCIP-000-process.md).

**`$ZEN`.** Horizen's token, an ERC-20 on Base with a supply cap of 21 million.

**Zendex Key.** The key, created in your browser, that owns your notes. It is not your wallet's private key.

**Zero-knowledge proof.** Proof that a statement is true without revealing why.

**`ZKZ`.** The ZENDEX token used to boost fee rewards.

**ZV1, ZV2, ZV3.** The three layers of the [roadmap](../../ROADMAP.md).
