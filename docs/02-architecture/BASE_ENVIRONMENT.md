# Why Base

ZENDEX is designed to settle on Base, an Ethereum rollup with chain ID `8453`. `$ZEN` is a native ERC-20 there, alongside deep USDC and ETH liquidity.

## What settlement on Base provides

1. The Base sequencer includes the transaction.
2. The contracts verify the proofs in that same transaction. An invalid proof reverts, so there is no pending or disputed trade.
3. Base publishes the data to Ethereum, and finality follows Ethereum's.

Proof verification settles whether an action is *valid*. Base and Ethereum settle whether it is *final*.

## What ZENDEX inherits

- **Sequencing.** Base's sequencer orders transactions and could delay them. Forced inclusion through Ethereum is a property of Base.
- **Public data.** Proofs, public inputs and events are visible to everyone.
- **Gas.** Fees on Base are paid in ETH, not `$ZEN`.

Network details are in the [Base documentation](https://docs.base.org).
