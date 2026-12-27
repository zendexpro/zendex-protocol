# FAQ

## What is ZENDEX?

A decentralized exchange designed for private trading on Base. It combines a constant-product AMM, a limit order book and liquidity positions behind one shielded vault.

## Where can I use it?

Visit [zendex.fi](https://zendex.fi) for current availability. This repository covers the design.

## How does ZENDEX compare to Uniswap or Aerodrome?

They compete on price for public trades, much of which reaches them through aggregators and wallets. ZENDEX is for people who come to it directly because they don't want the trade broadcast.

| | Public AMM | ZENDEX |
|---|---|---|
| Main strength | Depth and routing | Reduced exposure |
| How users arrive | Often through aggregators | Directly, through the app |
| Balances and positions | Public | Commitments |
| Limit orders | Usually visible | Price and size not published |
| Extra cost | None | Proving time and verification gas |

For a small swap where privacy doesn't matter, a deep public pool will often be the better choice. ZENDEX doesn't need to win that trade on day one.

## What does ZENDEX keep private?

It is designed to hide resting order details, which note you spend, and who owns a liquidity position. Deposits, withdrawals and pool movements are public. See [the privacy boundary](../02-architecture/OVERVIEW.md#the-privacy-boundary).

## Does ZENDEX eliminate MEV?

No. Hiding intent removes information that some strategies depend on, such as reading a resting order. Pool movements stay visible, so arbitrage remains.

## Is ZENDEX custodial?

The design is non-custodial. Deposits sit in a contract, and withdrawing takes a proof only you can make.

That isn't the same as trusting nobody. Several contracts can be upgraded by an admin role, so you rely on how that role is controlled. See [trust assumptions](../02-architecture/OVERVIEW.md#trust-assumptions).

## What happens if I lose my Zendex Key?

You lose access to your notes, and nobody can restore them. Back it up from the Account page. The backup restores the key but not your deposit history, so don't clear browser data while you have open deposits.

## How does cryptographic agility work?

Contracts look up their verifier in a registry instead of hard-coding it. A new verifier with the same interface can replace an old one without moving funds. Notes already in the tree still depend on the original hash. [More detail](../01-vision/CRYPTOGRAPHIC_AGILITY.md).

## Has ZENDEX been audited?

Hacken published a [smart contract audit](https://hacken.io/audits/zendex/sca-zendex-contracts-apr2026/) dated April 2026. Read it for the scope, findings and limitations. [SECURITY.md](../../SECURITY.md) lists reviews and how to report a problem.

## Why isn't the `$ZEN` staking vault on DexScreener?

DexScreener indexes trading pairs. The staking contract holds one token and has no pair, price or trades, so there is nothing to list. View it on [BaseScan](https://basescan.org/address/0x6BF7CF29a8bcE11Aa62Cf593d165C244fA4d3E31) or [Horizen's staking site](https://staking.horizen.io). TVL trackers such as DefiLlama can cover it through an adapter.

It is Horizen's contract, not ZENDEX's.

## How does ZENDEX approach compliance?

The design calls for an on-chain anti-money-laundering attestation when you deposit, with PureFi named as a partner on [zendex.fi](https://zendex.fi). Withdrawals are designed not to need one.

This is not legal advice. Rules depend on where you are.

## What is `ZKZ`?

A ZENDEX token that boosts a participant's share of fee rewards when staked. See [Fee engine](../03-economics/FEE_ENGINE.md#zkz-boosts).
