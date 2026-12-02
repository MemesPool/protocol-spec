# 06 Admin and trust

> Version 1.0.0. Internal review only.

## In short

The contracts have an owner and optional listers. They can pause new pools, change the rules for future pools and rescue funds sent to the contracts by mistake. They cannot touch an existing pool, stop a swap, change a pool's fee or move an LP's funds.

## Roles

| Role | Held by at deployment | Set by |
| --- | --- | --- |
| Owner | A single externally owned account, the deployer. There is no multisig or timelock | `Ownable2Step` |
| Lister | The same account as the owner | Owner, through `setLister` |

The owner of `FeeTierHook` and of `LaunchStageVerifier` is the same account at deployment.

## What the owner can do

| Power | Effect | Scope |
| --- | --- | --- |
| `setOpeningPaused`, `pauseOpening` | Pause or resume opening of new pools | New pools only |
| `setFeeConfig` | Change `minFee`, `maxFee`, `feeStep` within the hard bounds in [02](02-pool-keys.md) | Future pools only |
| `setPairAsset` | Add or remove a pair asset | Future pools only |
| `setVerifier` | Replace the eligibility verifier | Future pools only |
| `setOpenMode` | Allow any token with a valid pair, weakly eligible | Future pools only |
| `setLister` | Add or remove listers | Roles |
| `setLaunchHook` on the verifier | Approve or remove a launchpad hook generation | Future pools only |
| `emergencyWithdrawEth`, `emergencyWithdrawERC20`, `emergencyWithdrawERC721` | Move HYPE, ERC-20 or ERC-721 held by the hook, verifier or repricer to an address | Funds sent there by mistake |
| `transferOwnership`, `acceptOwnership` | Two-step ownership change | Roles |

## What listers can do

`setListed`, `setBlocked` (both in batches) and `pauseOpening`. A lister cannot unpause, change the grid, change pair assets or rescue funds.

## What nobody can do

| Not possible | Why |
| --- | --- |
| Pause, stop or tax swaps in an existing pool | The hook has no swap or liquidity callbacks. Its address flags enable `beforeInitialize` only |
| Change the fee of an existing pool | A static fee is part of the pool key |
| Touch LP positions or pool funds | LPs hold their own PositionManager NFTs. The hook holds no pool funds, and the PoolManager has no admin path to them |
| Withdraw from the PoolManager, the PositionManager or any user | The rescue functions only move what the Memes Pool contract itself holds |
| Renounce ownership | `renounceOwnership` reverts with `RenounceDisabled`, in all three contracts |
| Skip the gate | The hook never calls `initialize` itself, so v4 never skips `beforeInitialize` for it |

## Trust assumptions

To use a pool, you trust:

1. **Uniswap v4.** PoolManager and PositionManager behave as documented. They are the official deployment on Elysium and are not modified by Memes Pool.
2. **The pool you pick.** The hook proves a pool was valid when it was created. It does not vouch for price, liquidity or the token.
3. **The token.** Fee-on-transfer and rebasing tokens break accounting in any v4 pool. Launchpad tokens documented as having neither are the intended input. A lister who lists a token with such behaviour harms only those who provide liquidity to it.
4. **The launchpad.** Eligibility depends on the launchpad hook reporting stages correctly. The verifier trusts only hooks the owner approved.
5. **The owner key**, for the powers listed above. A compromised owner key could pause new pools, approve a bad verifier or list bad tokens. It could not move LP funds or touch existing pools.

A malicious verifier could approve wrong tokens or deny every open. It is called with `staticcall` and a gas cap, so it cannot move funds.

## Technical details

- `Ownable2Step`: a transfer needs `acceptOwnership` from the new owner, which prevents handing ownership to a wrong address.
- `Rescuable` is the shared base of `FeeTierHook`, `LaunchStageVerifier` and `PoolRepricer`. It adds `receive()` so stray HYPE can arrive, and the three `emergencyWithdraw` functions.
- A change to the owner or lister set emits an event. Every admin setter emits an event, so changes are visible to indexers.

## Open questions

- Moving the owner behind a multisig, a timelock or both.
- Whether lister and owner should be different accounts.
- A future public record of lister decisions.
