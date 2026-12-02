# 09 Deployment

> Version 1.0.0. Elysium mainnet, chain id 99901. Internal review only.

## In short

The two Memes Pool contracts are deployed on Elysium mainnet. Everything else they rely on is the official Uniswap v4 deployment on the same chain.

## Chain

| | |
| --- | --- |
| Network | Elysium |
| Chain id | 99901 |
| Gas token | HYPE |
| RPC | `https://rpc.elysium.kinetiq.xyz` |
| Explorer | [elysium.kinetiq.xyz](https://elysium.kinetiq.xyz) |

## Memes Pool contracts

| Contract | Address |
| --- | --- |
| `FeeTierHook` | [`0x24DB6c3058E518Df626d07A79d7707Cbd804e000`](https://elysium.kinetiq.xyz/address/0x24DB6c3058E518Df626d07A79d7707Cbd804e000) |
| `LaunchStageVerifier` | [`0xaB249c3bf80027139f5318350E9bC6d33f12D7f3`](https://elysium.kinetiq.xyz/address/0xaB249c3bf80027139f5318350E9bC6d33f12D7f3) |

Both contracts are verified on Sourcify, and a local build of the published source matches the on-chain runtime bytecode (immutables masked):

| Contract | Sourcify | Match |
| --- | --- | --- |
| `FeeTierHook` | [repo.sourcify.dev/99901/0x24DB6c3058E518Df626d07A79d7707Cbd804e000](https://repo.sourcify.dev/99901/0x24DB6c3058E518Df626d07A79d7707Cbd804e000) | runtime match, solc 0.8.26 |
| `LaunchStageVerifier` | [repo.sourcify.dev/99901/0xaB249c3bf80027139f5318350E9bC6d33f12D7f3](https://repo.sourcify.dev/99901/0xaB249c3bf80027139f5318350E9bC6d33f12D7f3) | runtime match, solc 0.8.26 |

Deployment date: 2026-12-01. The Elysium Explorer sits behind a bot challenge, so verification there is still pending a manual submission. The addresses are also recorded in [`deployments/elysium.json`](https://github.com/MemesPool/contracts/blob/main/deployments/elysium.json). A live smoke test (open a pool, mint, swap, collect, remove, burn) ran on 2026-12-02 and is recorded in [`deployments/elysium-smoketest-2026-12-02.json`](https://github.com/MemesPool/contracts/blob/main/deployments/elysium-smoketest-2026-12-02.json).

`FeeTierHook` is deployed through the CREATE2 factory at `0x4e59b44847b379578588920cA78FbF26c0B4956C` with a mined salt, so its address ends in exactly the `beforeInitialize` flag, `0x2000`. `LaunchStageVerifier` is deployed with CREATE.

## Configuration at deployment

| Setting | Value |
| --- | --- |
| Pair assets | HYPE (native), KNTQ, MONTRA |
| Fee grid | 3000 to 30000, step 1000 |
| Verifier | `LaunchStageVerifier` above |
| Approved launch hook | `0x6b1216A40B65c83e9c9e18a562C446697B8cf8EC` |
| `openMode` | Off |
| Opening paused | No |
| Owner and lister | One externally owned account |
| `PoolRepricer` | Not deployed |

The live values can differ from this table after an admin change. Read `feeConfig()`, `pairAssets()`, `openMode()`, `openingPaused()` and `owner()` on the hook for the current state.

## Uniswap v4 and other infrastructure

| Contract | Address |
| --- | --- |
| PoolManager | `0xE2e105d3F7209A9DA11f83cCf3E7398a753823F1` |
| PositionManager | `0x1d1C51b9d07fD27d36412A2b66CC23D19Eb3E518` |
| Universal Router | `0x1B341FDD55d56F8E08409A2C25DDFad93Eb03C1a` |
| StateView | `0x27eD73aE0652fdCf71d6793412A7525f32bE9dfE` |
| V4 Quoter | `0x379F556c5a748BD7Cc9baF0F7A344094Ac1814f5` |
| Permit2 | `0x000000000022D473030F116dDEE9F6B43aC78BA3` |
| CREATE2 factory | `0x4e59b44847b379578588920cA78FbF26c0B4956C` |
| WHYPE (not a pair asset) | `0xbA876237B0F021A6c6D852d6c26E107997cC5E81` |
| Launchpad hook | `0x6b1216A40B65c83e9c9e18a562C446697B8cf8EC` |
| Launchpad registry | `0xF1E2FA75422F889e565F3142bdbf60B28dce2aa7` |

## Verify it yourself

```sh
export ETH_RPC_URL=https://rpc.elysium.kinetiq.xyz
HOOK=0x24DB6c3058E518Df626d07A79d7707Cbd804e000

cast call $HOOK "poolManager()(address)"
cast call $HOOK "feeConfig()((uint24,uint24,uint24))"
cast call $HOOK "pairAssets()(address[])"
cast call $HOOK "verifier()(address)"
cast call $HOOK "owner()(address)"
cast call $HOOK "tickSpacingForFee(uint24)(int24)" 10000
```

## Technical details

- Library versions: solc 0.8.26, EVM cancun, Uniswap v4-core 1.0.2, v4-periphery 1.0.4, OpenZeppelin 5.7.0.
- The source is in [contracts](https://github.com/MemesPool/contracts). Verify that the deployed bytecode matches a build from that source before you rely on it.

## Open questions

- Verification of both contracts on the official Elysium Explorer, once it accepts programmatic submissions.
