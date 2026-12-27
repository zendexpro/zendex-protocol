# Ecosystem alignment

ZENDEX depends on three things it does not control: Base, Horizen and `$ZEN`.

| Layer | Provides | Operated by |
|---|---|---|
| **01 Base** | EVM settlement, liquidity and distribution | Base |
| **02 Horizen** | Privacy and zero-knowledge ecosystem, governed by the Horizen DAO | Horizen |
| **03 `$ZEN`** | Economic denominator and utility asset | Horizen |
| **04 ZENDEX** | Confidential execution for swaps, orders and liquidity | ZENDEX |

```mermaid
flowchart BT
    B["01 Base<br/>settlement"] --> Z["04 ZENDEX<br/>confidential execution"]
    H["02 Horizen<br/>privacy ecosystem"] --> Z
    T["03 $ZEN<br/>economic denominator"] --> Z
    H --- T
```

**Why Base.** `$ZEN` is a native ERC-20 on Base, and USDC and ETH liquidity are already there. ZENDEX can settle where its main asset and its users are.

**Why `$ZEN`.** Fees arrive in whichever token was traded. Converting them to one asset makes distribution simple and ties protocol activity to the Horizen ecosystem. See the [fee engine](../03-economics/FEE_ENGINE.md) for how it works.

**Independence.** Horizen's token and staking contracts are external references here. Listing them does not mean Horizen operates, audits or guarantees ZENDEX.
