# 01 Architecture

> Version 1.0.0. Internal review only.

## In short

Two Memes Pool contracts sit next to an unmodified Uniswap v4 deployment on Elysium. The hook runs once per pool, at creation. Everything after that is plain Uniswap v4.

![Layered diagram of Memes Pool: Elysium at the base, the Uniswap v4 stack above it, the Memes Pool hook and verifier on the side, and LPs and traders on top](../diagrams/hub.svg)

## Components

| Component | Address on Elysium | Notes |
| --- | --- | --- |
| `FeeTierHook` | `0x24DB6c3058E518Df626d07A79d7707Cbd804e000` | CREATE2, address low bits are exactly the `beforeInitialize` flag `0x2000` |
| `LaunchStageVerifier` | `0xaB249c3bf80027139f5318350E9bC6d33f12D7f3` | Plugged into the hook as its eligibility verifier |
| PoolManager | `0xE2e105d3F7209A9DA11f83cCf3E7398a753823F1` | Uniswap v4 core |
| PositionManager | `0x1d1C51b9d07fD27d36412A2b66CC23D19Eb3E518` | Mints and manages position NFTs |
| Universal Router | `0x1B341FDD55d56F8E08409A2C25DDFad93Eb03C1a` | Swaps |
| StateView | `0x27eD73aE0652fdCf71d6793412A7525f32bE9dfE` | Pool state reads |

All addresses are listed with checks in [09](09-deployment.md).

## Opening a pool

```mermaid
sequenceDiagram
    participant U as Opener
    participant P as PositionManager
    participant M as PoolManager
    participant H as FeeTierHook
    participant V as LaunchStageVerifier
    U->>P: multicall(initializePool, modifyLiquidities)
    P->>M: initialize(key, sqrtPriceX96)
    M->>H: beforeInitialize(sender, key, sqrtPriceX96)
    H->>V: isEligible(token) (staticcall, gas capped)
    V-->>H: true or false
    H-->>M: selector, or a revert with a named error
    M-->>P: pool created
    P->>M: mint position, settle
    M-->>U: position NFT
```

The hook validates the key, stores a registry record and emits `PoolOpened`. If any rule fails, the PoolManager reverts the whole initialize with the hook's error wrapped inside it.

## After the pool exists

Swaps, liquidity changes and fee collection are calls to the PoolManager through the Universal Router and the PositionManager. The hook has no swap or liquidity callbacks. Its address flags enable `beforeInitialize` and nothing else, and every other callback in the contract reverts with `HookNotImplemented`.

```mermaid
flowchart LR
    T["Trader"] --> UR["Universal Router"] --> PM["PoolManager"]
    L["LP"] --> POSM["PositionManager"] --> PM
    PM -. "once, at creation" .-> H["FeeTierHook"]
    H -. "staticcall" .-> V["LaunchStageVerifier"]
    V -. "reads" .-> LP["Launchpad hook"]
```

## Technical details

- **Single permission.** `getHookPermissions()` returns `beforeInitialize: true` and every other flag false. The constructor validates this against the hook's own address.
- **No self-call.** Uniswap v4 skips `beforeInitialize` when the hook itself calls `initialize`. The hook never calls the PoolManager, so no path bypasses the gate.
- **Immutable wiring.** The PoolManager address is an immutable of the hook. The verifier, the grid and the pair assets are owner-configurable for future pools, see [06](06-admin-and-trust.md).
- **Bounded external calls.** The hook calls the verifier with `staticcall` and a 500,000 gas cap. A revert, malformed return data or running out of gas counts as "not eligible".

## Open questions

- None for the architecture itself. Open points about the admin model are in [06](06-admin-and-trust.md).
