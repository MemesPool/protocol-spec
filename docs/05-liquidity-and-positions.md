# 05 Liquidity and positions

> Version 1.0.0. Internal review only.

## In short

Liquidity providers use the Uniswap v4 PositionManager exactly as they would for any v4 pool. They hold the position NFT, they earn the whole LP fee, and the hook is not involved after the pool is created. There is no protocol fee.

## Opening and seeding in one transaction

`PositionManager.multicall` can open a pool and seed it atomically:

1. `initializePool(key, sqrtPriceX96)`.
2. `modifyLiquidities(abi.encode(actions, params), deadline)` with the actions `MINT_POSITION (0x02)`, `SETTLE_PAIR (0x0d)` and, for a HYPE pair, `SWEEP (0x14)` to return unused native HYPE.

Parameters:

| Action | Parameters |
| --- | --- |
| `MINT_POSITION` | `(key, tickLower, tickUpper, liquidity, amount0Max, amount1Max, owner, hookData)` with empty `hookData` |
| `SETTLE_PAIR` | `(currency0, currency1)` |
| `SWEEP` | `(currency0, recipient)` where `currency0` is native HYPE |

Native HYPE is attached as `value`. ERC-20 sides need `token.approve(Permit2)` and `Permit2.approve(token, PositionManager, amount, expiry)`, or a Permit2 signature through `PositionManager.permit`.

## Managing a position

| Goal | Actions |
| --- | --- |
| Add liquidity | `INCREASE_LIQUIDITY (0x00)`, `SETTLE_PAIR`, and `SWEEP` for a HYPE pair |
| Collect fees | `DECREASE_LIQUIDITY (0x01)` with zero liquidity and zero minimums, then `TAKE_PAIR (0x11)` |
| Remove liquidity | `DECREASE_LIQUIDITY` with the liquidity and minimums, then `TAKE_PAIR` |
| Close completely | `BURN_POSITION (0x03)` then `TAKE_PAIR`. Burning also removes remaining liquidity and owed fees |

A second LP opens its own position with `MINT_POSITION`. Positions are independent NFTs.

## Swaps

Swaps use the Universal Router command `V4_SWAP (0x10)` with `SWAP_EXACT_IN_SINGLE (0x06)`, `SETTLE_ALL (0x0c)` and `TAKE_ALL (0x0f)`. On Elysium the single-hop params struct has six fields, including `minHopPriceX36`, and MUST be encoded as one struct argument. Quote with the V4 Quoter.

## Fees

- The LP fee equals the pool's static fee. LPs earn all of it.
- The hook takes nothing. It has no swap callbacks and no delta-returning flags.
- Uniswap v4 has a protocol fee switch controlled by Uniswap governance. The fork tests assert that it is zero on pools opened against the real deployment at the pinned test block. Memes Pool does not control it. If it is ever turned on, LPs earn the fee minus that share.

## Holder rewards

Launchpad tokens exclude the PoolManager from holder rewards. The token side of a position therefore earns no launchpad holder rewards while it sits in a pool, and nothing gets stuck. LPs should know this before providing liquidity.

## Technical details

- Full range for a pool is `minUsableTick(tickSpacing)` to `maxUsableTick(tickSpacing)`.
- `amount0Max` and `amount1Max` MUST be tight. They are the protection against a pool that was initialized first at a bad price, see [08](08-security-considerations.md).
- The [SDK](https://github.com/MemesPool/sdk) builds all of these encodings. The Foundry fork tests in [contracts](https://github.com/MemesPool/contracts) exercise them against the real v4 deployment.

## Open questions

- None.
