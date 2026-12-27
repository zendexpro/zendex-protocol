# Private order book

A public limit order tells everyone your price and size while it waits. A ZENDEX order is designed to rest on-chain as a **spot commitment**, a hash that reveals neither.

<img src="../../assets/private-order.png" alt="A public limit order shows its maker, side, pair, size and price. The same order on ZENDEX shows only a commitment and a checked proof." width="100%">

## Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open: create order proof
    Open --> Executed: match proof
    Open --> CancelRequested: cancel request proof
    CancelRequested --> Cancelled: refund note created
    Executed --> [*]: output notes created
    Cancelled --> [*]
```

1. **Create.** You spend a note and commit to a side, pair, price and amount.
2. **Match.** An operator finds compatible orders off-chain and submits a proof of the match.
3. **Settle.** The contracts verify the proof and create output notes for both sides.
4. **Cancel.** You prove ownership and request cancellation. The refund returns as a new note.

Creating, matching, requesting cancellation and cancelling each have their own verifier.

## Operator trust

| The operator | |
|---|---|
| Can | See what it needs to match orders, choose when to match, delay, or go offline |
| Is designed not to be able to | Execute at a price worse than your limit, or redirect your output |

Hidden from the public is not the same as hidden from the operator. Reducing what the operator sees is a goal of the ZV3 [confidential computation](../../ROADMAP.md#zv3-frontier) work.

## Stablecoins in V1

USDC is the core quote asset. USDT and DAI would be available in the order book only, with no AMM pools. The reasons are in [Stablecoin strategy](../03-economics/STABLECOIN_STRATEGY.md).
