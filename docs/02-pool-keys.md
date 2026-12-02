# 02 Pool keys

> Version 1.0.0. Internal review only. Normative keywords MUST, SHOULD and MAY are used as in RFC 2119.

## In short

A Memes Pool pool is a Uniswap v4 pool whose key passes six checks, run in a fixed order when the pool is created. The fee is static and sits on a grid of 28 tiers. The tick spacing is the fee divided by 50. One side is a pair asset and the other side is an eligible token.

## The pool key

A Uniswap v4 `PoolKey` has five fields. For Memes Pool they are constrained as follows.

| Field | Rule |
| --- | --- |
| `currency0` | MUST be the lower address of the two currencies. Native HYPE is the zero address, so it is always `currency0` when present |
| `currency1` | MUST be the higher address |
| `fee` | MUST be a static fee on the grid below. The dynamic fee flag `0x800000` MUST NOT be set |
| `tickSpacing` | MUST equal `fee / 50` using integer division |
| `hooks` | MUST be the `FeeTierHook` address |

The pool id is `keccak256(abi.encode(key))`, as in Uniswap v4.

## Fee grid

Fees are in hundredths of a basis point, so 3000 is 0.3% and 10000 is 1%.

| Parameter | Deployed value | Meaning |
| --- | --- | --- |
| `minFee` | 3000 | 0.3% |
| `maxFee` | 30000 | 3.0% |
| `feeStep` | 1000 | 0.1% |

A fee is allowed when `minFee <= fee <= maxFee` and `(fee - minFee) % feeStep == 0`. With the deployed values that gives 28 tiers: 0.3%, 0.4% and so on up to 3.0%.

| Fee | `fee` value | `tickSpacing` |
| --- | --- | --- |
| 0.3% | 3000 | 60 |
| 1.0% | 10000 | 200 |
| 2.0% | 20000 | 400 |
| 3.0% | 30000 | 600 |

The owner can change the grid for future pools. The hook enforces hard bounds on any grid it will accept:

- `100 <= minFee <= maxFee <= 100000`, that is 0.01% to 10%.
- `minFee` and `feeStep` MUST be multiples of 50, so the tick spacing is always an integer.
- `(maxFee - minFee) % feeStep == 0`, so the maximum sits on the grid.

A grid change does not affect existing pools. A static fee is part of the key, so a pool keeps its fee for life. See [MIP-2](https://github.com/MemesPool/mips/blob/main/mips/mip-0002.md).

## Tick spacing

`tickSpacing = fee / 50`. This is the ratio of Uniswap v3 (0.05% gives 10, 0.3% gives 60, 1% gives 200) extended linearly. A higher fee gets a wider spacing, because those pools are for volatile assets.

Full range for a spacing `s` is `minUsableTick(s)` to `maxUsableTick(s)`, which are the minimum and maximum ticks rounded toward zero to a multiple of `s`.

## Pair assets

| Asset | Address | Decimals |
| --- | --- | --- |
| HYPE (native) | `0x0000000000000000000000000000000000000000` | 18 |
| KNTQ | `0xe45a355d9e9cAd2aD85F2d03E3eE3102A036acF0` | 18 |
| MONTRA | `0x063F7Cc5339f92a5FD7BaF3D22233044FdA1F327` | 18 |

At least one currency MUST be in the pair asset set. Wrapped HYPE (WHYPE) is not a pair asset: pools use native HYPE, and a key containing WHYPE is rejected with `NoPairAsset`. See [MIP-3](https://github.com/MemesPool/mips/blob/main/mips/mip-0003.md).

If both currencies are pair assets, as with KNTQ and MONTRA, the side with the stronger eligibility is recorded as the token and the other as the pair. A tie records currency1 as the token.

## Validation order

`beforeInitialize(sender, key, sqrtPriceX96)` MUST be called by the PoolManager. It then checks, in this order, and reverts with the first error that applies. The PoolManager wraps the error in `WrappedError(hook, beforeInitialize.selector, error, HookCallFailed)`.

| Order | Error | Condition |
| --- | --- | --- |
| 1 | `OpeningPaused` | The owner has paused new pools |
| 2 | `DynamicFeeNotAllowed` | The dynamic fee flag is set |
| 3 | `FeeOutOfRange` | `fee < minFee` or `fee > maxFee` |
| 4 | `FeeNotOnGrid` | `(fee - minFee) % feeStep != 0` |
| 5 | `TickSpacingMismatch` | `tickSpacing != fee / 50` |
| 6 | `NoPairAsset` | Neither currency is a pair asset |
| 7 | `TokenNotEligible` | The other currency is not eligible, see [03](03-eligibility.md) |
| 8 | `PoolAlreadyRegistered` | The id is already in the registry |

The checks rely on the PoolManager for currency ordering, hook address flags and tick spacing bounds. `checkKey(key)` runs the same logic as a view and also returns `WrongHook` and `CurrenciesOutOfOrder`. It returns `(ok, reason, token, pair)`, so a frontend can check a key before sending a transaction.

## Technical details

- `buildPoolKey(token, pair, fee)` on the hook returns the sorted key with `tickSpacing = fee / 50`. It reverts with `SameAddress` if both addresses are equal. It does not check the grid.
- `isFeeAllowed(fee)` is the grid check as a view.
- The hook does not check the starting price. See [08](08-security-considerations.md).

## Open questions

- Whether the grid should have a finer step, such as 0.05%. Every extra tier splits liquidity across more pools for the same token and pair. The grid is currently owner-configurable.
