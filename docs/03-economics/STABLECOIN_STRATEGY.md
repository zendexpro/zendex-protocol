# Stablecoin strategy

**In V1, USDC is the only stablecoin with AMM pools. USDT and DAI trade in the order book only.**

## Why USDC for the AMM

An AMM needs deep pools to give good prices. Splitting the same capital across three stablecoins makes every pool shallower.

Here is a constant-product example, before fees, for a $10,000 trade:

| Setup | Quote reserve per pool | Price impact |
|---|---|---|
| One USDC pool | $1,000,000 | About 1.0% |
| Split across three pools | $333,333 | About 2.9% |

The figures are illustrative. Impact here is the shortfall against the starting price: trade size ÷ (reserve + trade size).

USDC is also issued natively on Base by Circle, so the main quote asset doesn't depend on a bridge.

## Why USDT and DAI fit the order book

A limit order needs a counterparty, not a seeded pool. Listing a pair there costs no protocol liquidity, and demand for it becomes visible before anyone commits capital.

| | AMM pool | Order book |
|---|---|---|
| Needs seeded liquidity | Yes | No |
| Executes instantly | Yes | Only when matched |
| Cost of an unused pair | Idle capital | Almost none |

## When this could change

Secondary stablecoin pools are a [ZV2](../../ROADMAP.md#zv2-connectivity) item. The case for one would be steady order book volume, enough committed liquidity, and USDC pools that stay deep without it.
