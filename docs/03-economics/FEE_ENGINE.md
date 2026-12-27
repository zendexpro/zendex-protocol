# Fee engine

Trades pay a fee in the token being traded. The fee engine is designed to convert protocol fees to `$ZEN` and share them with the people who make the exchange work.

```mermaid
flowchart LR
    T["Trades"] --> F["Fees in the<br/>traded token"]
    F --> LP["Pool share<br/>for LPs"]
    F --> E["RewardsEngine"]
    E --> C["Convert to $ZEN"]
    C --> S["$ZEN stakers"]
    C --> M["LPs and<br/>market makers"]
    C --> R["Treasury"]
    C --> K["Trader cashback"]
```

| Recipient | Why they share in fees |
|---|---|
| Liquidity providers | Supply the pools that trades use |
| Market makers | Add depth to the order book |
| `$ZEN` stakers | Tie ZENDEX activity to the Horizen ecosystem |
| Traders | Receive cashback on what they pay |
| Treasury | Funds development and security |

**Why one payout asset.** Fees arrive in many tokens. Converting them to `$ZEN` keeps accounting simple and makes it the common denominator of the protocol.

## `ZKZ` boosts

`ZKZ` is the ZENDEX token designed to boost a participant's share of fee rewards. The boost grows with the amount staked and the length of the lock.

## What this does not promise

Fees depend on volume, which can be zero. Converting them to `$ZEN` is a market trade with price impact. Nothing here is a yield estimate or a claim about the price of `$ZEN` or `ZKZ`.
