# Roadmap

<img src="assets/roadmap.png" alt="ZV1 Core, ZV2 Connectivity and ZV3 Frontier." width="100%">

Each layer builds on the one before.

## ZV1: Core

The shielded execution layer.

- Shielded vault for deposits, withdrawals, splits and joins
- Private swaps against constant-product pools
- Private limit orders, with [secondary stablecoins in the order book only](docs/03-economics/STABLECOIN_STRATEGY.md)
- Shielded liquidity positions
- Noir and Barretenberg proofs, verified on Base
- `$ZEN` [fee accounting](docs/03-economics/FEE_ENGINE.md)

## ZV2: Connectivity

Wider routing and liquidity.

- Router-to-router connectivity
- Solver discovery
- Aggregator connections. Odos, 1inch and Li.Fi are candidates, not announced partners
- Evaluation of more stablecoin pools

Aggregators would bring flow to the pools. Private execution stays with ZENDEX.

## ZV3: Frontier

Confidential computing.

- Private tooling based on trusted execution environments
- Institutional routing and private request-for-quote flow
- New proof systems, including research into [post-quantum readiness](docs/01-vision/CRYPTOGRAPHIC_AGILITY.md#post-quantum-readiness)

The roadmap shows direction, not dates. Plans can change.
