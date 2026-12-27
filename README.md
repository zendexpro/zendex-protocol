<p align="center"><img src="assets/banner.png" alt="ZENDEX: private swaps, limit orders and liquidity, verified on Base by zero-knowledge proofs." width="100%"></p>

<p align="center">
  <a href="docs/02-architecture/BASE_ENVIRONMENT.md"><img alt="Network: Base" src="assets/badge-network.svg"></a>
  <a href="docs/02-architecture/PROOF_SYSTEM.md"><img alt="Stack: Noir and Barretenberg" src="assets/badge-stack.svg"></a>
  <a href="LICENSE"><img alt="License: Apache 2.0" src="assets/badge-license.svg"></a>
</p>

<p align="center">
  <a href="https://zendex.fi"><b>Website</b></a> ·
  <a href="docs/02-architecture/OVERVIEW.md">Architecture</a> ·
  <a href="ROADMAP.md">Roadmap</a> ·
  <a href="docs/04-reference/FAQ.md">FAQ</a> ·
  <a href="https://x.com/zendexfi">X</a>
</p>

On most exchanges, every trade is also an announcement. ZENDEX is a decentralized exchange designed so you can trade on Base without broadcasting your orders, positions and strategy. Zero-knowledge proofs let anyone check that the rules were followed, without seeing what you kept private.

## Your order is your business

<img src="assets/private-order.png" alt="Side by side: a public limit order shows its maker, side, pair, size and price while it waits. The same order on ZENDEX shows only a commitment and a checked proof." width="100%">

A public order tells the market what you want before you get it. A ZENDEX order is designed to rest on-chain as a commitment that reveals none of those details.

- **Position telegraphing.** Public trades expose your size and direction to anyone watching.
- **Copyable strategies.** Public order flow can be mapped, mirrored and front-run.
- **Permanent wallet trails.** Public ledgers link your wallets, timing and counterparties for good.

[Why privacy matters →](docs/01-vision/WHY_PRIVACY.md)

## One vault, three ways to use it

| | What it does |
|---|---|
| **Private swaps** | Trade against a constant-product pool, with proof that pricing and slippage hold |
| **Private limit orders** | Set your price without publishing it, then settle by proof |
| **Private liquidity** | Earn from pools while your position stays a commitment, not a public balance |

## How it works

<img src="assets/how-it-works.png" alt="Four steps. Deposit: tokens enter the vault and you hold a private note. Prove: your browser proves the action follows the rules. Verify: contracts on Base check the proof. Settle: the old note is spent and a new one is created." width="100%">

The secrets behind your notes stay in your browser. The chain sees proofs and commitments, and rejects anything that breaks the rules.

[Explore the architecture →](docs/02-architecture/OVERVIEW.md)

## Built around `$ZEN`

| Layer | Role |
|---|---|
| **Base** | Settlement, liquidity and distribution |
| **Horizen** | Privacy and zero-knowledge ecosystem |
| **`$ZEN`** | Economic denominator and utility asset |
| **ZENDEX** | Confidential execution |

The fee engine is designed to convert protocol fees into `$ZEN` for the people who make the exchange work: liquidity providers, market makers, stakers and traders.

[See the fee engine →](docs/03-economics/FEE_ENGINE.md)

## Where it's going

<img src="assets/roadmap.png" alt="ZV1 Core: private swaps, limit orders and liquidity in one shielded vault. ZV2 Connectivity: routing to wider liquidity through routers, solvers and aggregators. ZV3 Frontier: confidential computing and institutional order flow." width="100%">

[Read the roadmap →](ROADMAP.md)

## Go deeper

| Topic | Read |
|---|---|
| Vision | [Why privacy](docs/01-vision/WHY_PRIVACY.md) · [Ecosystem](docs/01-vision/ECOSYSTEM_ALIGNMENT.md) · [Cryptographic agility](docs/01-vision/CRYPTOGRAPHIC_AGILITY.md) |
| Architecture | [Overview](docs/02-architecture/OVERVIEW.md) · [Private AMM](docs/02-architecture/PRIVATE_ZK_AMM.md) · [Order book](docs/02-architecture/PRIVATE_ORDER_BOOK.md) · [Proof system](docs/02-architecture/PROOF_SYSTEM.md) · [Base](docs/02-architecture/BASE_ENVIRONMENT.md) |
| Economics | [Fee engine](docs/03-economics/FEE_ENGINE.md) · [Stablecoins](docs/03-economics/STABLECOIN_STRATEGY.md) · [`$ZEN` staking](docs/03-economics/ZEN_STAKING_ALIGNMENT.md) |
| Reference | [FAQ](docs/04-reference/FAQ.md) · [Glossary](docs/04-reference/GLOSSARY.md) · [Citation guide](docs/04-reference/CITATION_GUIDE.md) |
| Take part | [Contributing](CONTRIBUTING.md) · [Proposals](governance/ZCIP-000-process.md) · [Security](SECURITY.md) |

---

This repository describes the ZENDEX protocol design. Visit [zendex.fi](https://zendex.fi) for current availability. Licensed under [Apache 2.0](LICENSE). Not financial advice.
