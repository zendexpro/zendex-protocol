# `$ZEN` staking alignment

Horizen runs `$ZEN` staking on Base. The ZENDEX design would send it a share of protocol fees, so trading activity supports the people who stake.

## Horizen's contracts

These are external to ZENDEX, which does not own or control them.

| Contract | Address on Base |
|---|---|
| `$ZEN` token | [`0xf43eB8De897Fbc7F2502483B2Bef7Bb9EA179229`](https://basescan.org/token/0xf43eB8De897Fbc7F2502483B2Bef7Bb9EA179229) |
| `ZenStaker` | [`0x6BF7CF29a8bcE11Aa62Cf593d165C244fA4d3E31`](https://basescan.org/address/0x6BF7CF29a8bcE11Aa62Cf593d165C244fA4d3E31) |

Stake at [staking.horizen.io](https://staking.horizen.io). The program was authorized by the Horizen DAO in [ZenIP-42408](https://horizen.discourse.group/t/zenip-42408-authorization-of-zen-allocation-for-a-phased-alignment-first-zen-staking-program/1086).

## How the staking contract works

From its [verified source](https://repo.sourcify.dev/8453/0x6BF7CF29a8bcE11Aa62Cf593d165C244fA4d3E31):

- **Stake and earn `$ZEN`.** The staked token and the reward token are the same.
- **No lock-up.** `withdraw` has no waiting period.
- **Pro-rata rewards.** Each reward streams over 30 days, shared by earning power.
- **Approved funders only.** `notifyRewardAmount` accepts calls only from addresses that Horizen's admin has approved.

## How ZENDEX would connect

```mermaid
flowchart LR
    A["ZENDEX<br/>earns fees"] --> B["Fees converted<br/>to $ZEN"]
    B --> C["Horizen approves a<br/>ZENDEX reward notifier"]
    C --> D["Rewards stream<br/>to stakers"]
```

Horizen decides which addresses can fund rewards, so this connection needs its approval.

Reward rates vary and are not guaranteed.
