# 04 Registry

> Version 1.0.0. Internal review only.

## In short

Every pool the hook accepts is recorded on chain. A frontend or an indexer can list pools, list pools per token and rebuild any pool key with plain view calls, without scanning logs.

## Record

When a pool opens, the hook stores one record, appends the pool id to a global list and to a per-token list, and emits an event.

| Field | Type | Meaning |
| --- | --- | --- |
| `token` | address | The currency the hook labelled as the token |
| `openedAt` | uint40 | Block timestamp of the open |
| `fee` | uint24 | The fee in hundredths of a basis point |
| `tickSpacing` | int24 | `fee / 50` |
| `exists` | bool | True for every stored record |
| `pair` | address | The currency the hook labelled as the pair asset |
| `initializer` | address | The `sender` the PoolManager passed to the hook |

Event:

```solidity
event PoolOpened(
    PoolId indexed poolId,
    address indexed token,
    address indexed pair,
    uint24 fee,
    int24 tickSpacing,
    uint160 sqrtPriceX96,
    address initializer,
    address origin
);
```

## Who opened a pool

`initializer` is whoever called `PoolManager.initialize`. When a pool is opened through `PositionManager.multicall`, that is the PositionManager address, not the user. `origin` in the event is `tx.origin` and is for information only. The hook never uses it for authorization.

To show who opened a pool in an interface, use `origin` from the event or the recipient of the first position.

## Views

| View | Returns |
| --- | --- |
| `poolCount()` | Number of registered pools |
| `poolIdAt(index)` | The id at a position |
| `getPoolIds(offset, limit)` | A page of ids in opening order |
| `tokenPoolCount(token)` | Number of pools for a token |
| `getTokenPoolIds(token, offset, limit)` | A page of ids for a token |
| `isRegistered(id)` | Whether an id is in the registry |
| `poolRecord(id)` | The record above |
| `poolKeyOf(id)` | The rebuilt `PoolKey`. Reverts with `PoolNotRegistered` for an unknown id |
| `buildPoolKey(token, pair, fee)` | The sorted key for the inputs |
| `checkKey(key)` | `(ok, reason, token, pair)` |
| `isEligible(token)`, `isFeeAllowed(fee)`, `isPairAsset(asset)` | Rule checks |
| `feeConfig()`, `pairAssets()` | Current grid and pair asset set |
| `listedTokens(offset, limit)`, `listedTokenCount()`, `isListed(token)` | The hand-listed set |

Pages are capped at 500 entries. A larger `limit` is clamped to 500, and an `offset` past the end returns an empty array.

## Technical details

- The record stays valid after the owner changes the fee grid or the pair assets. It describes the pool as it was opened.
- A pool opened by someone else at a bad price is still a registered pool. The registry says nothing about price or liquidity. Read those from StateView, see [08](08-security-considerations.md).
- Pool state (price, tick, liquidity) comes from the PoolManager through StateView. `Initialize`, `Swap` and `ModifyLiquidity` events come from the PoolManager.

## Open questions

- Whether a future version adds a way to mark a registered pool as retired. Not decided.
