# Private ZK AMM

The pools use the constant-product rule, `x · y = k`, across the full price range. What differs from a public AMM is who is seen trading: a swap spends a note and creates a note, instead of debiting and crediting wallets.

## Swap

```mermaid
sequenceDiagram
    participant B as Your browser
    participant R as Relayer
    participant A as AmmManager
    participant P as Pool
    B->>B: Prove the note exists
    B->>B: Prove the swap is valid
    B->>R: Two proofs
    R->>A: Submit
    A->>A: Verify proofs, mark note spent
    A->>P: Trade tokens
    A->>A: Add output note to the tree
    A-->>B: New note, dust to your dust address
```

You receive exactly the quoted output as a new note. The slippage tolerance holds back part of your input so the swap still succeeds if the price moves. The unused part goes to your **dust address**, a normal address derived from your Zendex Key.

## Liquidity

Adding liquidity spends a note and records your pool share against a commitment. Removing it requires a proof that you own the position. There is no LP token balance in your wallet to observe.

## What stays visible

Pools hold real tokens, so their reserves and each change to them are public. An observer can see *that* a trade of a given size reached a pool. The design goal is that they can't tell *whose* it was.

## Assets

The design covers WETH, `$ZEN`, USDC, cbBTC and `ZKZ`. USDC is the core stablecoin, for the reasons in [Stablecoin strategy](../03-economics/STABLECOIN_STRATEGY.md).
