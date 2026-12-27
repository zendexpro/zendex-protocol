# Why privacy

On a public exchange, every trade is also a disclosure. ZENDEX treats that disclosure as an execution cost and tries to reduce it.

## The cost of public execution

| Exposure | What others learn | What it costs you |
|---|---|---|
| **Position telegraphing** | Size and direction, before and after you trade | Others can trade ahead of your next move |
| **Copyable strategies** | The pattern across your orders | Your edge can be mapped and mirrored |
| **Permanent wallet trails** | Links between wallets, timing and counterparties | Old activity stays searchable forever |

Traditional venues limit who sees an order before it executes. Most on-chain venues don't, which is one reason larger participants hold back.

## What ZENDEX aims to reduce

- **Position exposure.** Holdings and LP positions are commitments, not public balances.
- **Strategy exposure.** Order price and size are not published when an order is placed.
- **Metadata exposure.** Fewer traces connect wallets, timing and counterparties.

## Private does not mean unverifiable

Hiding inputs doesn't require trusting whoever hides them. Each action comes with a proof that the rules were followed, and anyone can check that the contracts accepted it.

## What privacy does not do

- It doesn't remove all MEV. AMM pool movements are visible, so price effects can still be observed and arbitraged.
- It doesn't hide deposits and withdrawals. They are ordinary token transfers.
- It doesn't help if your own behavior links you, such as withdrawing the exact amount you just deposited.
