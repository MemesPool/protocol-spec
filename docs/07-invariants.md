# 07 Invariants

> Version 1.0.0. Internal review only. These are properties the design intends to hold. Each names how it is tested or enforced.

## In short

A short list of statements that must always be true of the deployed contracts. If one fails, the system has a bug.

## Invariants

| ID | Statement | Enforced or tested by |
| --- | --- | --- |
| INV-1 | Every pool initialized with the hook's address is in the registry | The hook is the only path to `beforeInitialize` for its keys. Invariant campaign in `test/invariant` |
| INV-2 | A registered pool's key satisfies the rules in [02](02-pool-keys.md) as they were when it opened: static fee on the grid, `tickSpacing == fee / 50`, one side a pair asset, the other side eligible | `beforeInitialize` validation. Unit and fuzz tests |
| INV-3 | A pool id appears in the registry at most once, and `poolCount()` equals the length of the global list | `PoolAlreadyRegistered`, invariant campaign |
| INV-4 | The sum over tokens of `tokenPoolCount(token)` equals `poolCount()` | Invariant campaign |
| INV-5 | The hook's address flags enable `beforeInitialize` and no other callback | Constructor check with `Hooks.validateHookPermissions`. Fork test on the deployed address |
| INV-6 | Every callback other than `beforeInitialize` reverts with `HookNotImplemented` | Unit tests |
| INV-7 | The fee and tick spacing of an existing pool never change | Static fee is part of the pool key |
| INV-8 | Changing the grid, pair assets, verifier or `openMode` does not change any existing registry record or pool | Unit tests. Settings are read only in `beforeInitialize` |
| INV-9 | A blocked token is never eligible, whatever the lists, verifier or `openMode` say | Rule order in [03](03-eligibility.md). Unit tests |
| INV-10 | Whenever the verifier returns true for a token, that token is the launched side of a pool on an owner-approved launch hook, and the pool's stage is between 2 and 4 | `LaunchStageVerifier` unit tests and fork tests on real launchpad tokens |
| INV-11 | `renounceOwnership` reverts in `FeeTierHook`, `LaunchStageVerifier` and `PoolRepricer` | `RenounceDisabled` unit test |
| INV-12 | The fee grid always satisfies the hard bounds: `100 <= minFee <= maxFee <= 100000`, `minFee` and `feeStep` multiples of 50, `maxFee` on the grid | `_setFeeConfig`, including at construction |
| INV-13 | The hook never holds LP funds. Only stray transfers can sit in it, and only the owner can move them | No hook callback receives or settles pool deltas |
| INV-14 | A paused hook rejects every new pool and affects no existing pool | `OpeningPaused` check. Fork test with pools that do not use the hook |

## Out of scope

These are properties of Uniswap v4 and are assumed, not re-proved: conservation of funds in the PoolManager, correct fee accounting, correct position accounting in the PositionManager.

## Technical details

- Offline suites run with `FORK_TESTS=false forge test`. Fork suites run against the real v4 deployment on Elysium at a pinned block and are skipped if the RPC is unreachable.
- Tests prove the properties above for the tested inputs. They are not a formal verification and not an audit.

## Open questions

- A formal specification of the hook in a tool such as Certora or Halmos.
