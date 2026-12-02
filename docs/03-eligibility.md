# 03 Eligibility

> Version 1.0.0. Internal review only.

## In short

Only a graduated launchpad token, or a token the operators have listed by hand, can have a pool opened. Graduation is not taken from an API or an allowlist. A verifier contract reads it from the launchpad hook on chain, and the result cannot be faked by a token pointing at someone else's pool.

## Rules

`eligibility(token)` is evaluated in this order. The first rule that applies decides.

| Order | Rule | Result |
| --- | --- | --- |
| 1 | The token is the zero address, or is on the block list | Not eligible. The block list overrides everything |
| 2 | The token is on the list kept by listers | Eligible |
| 3 | The verifier says yes | Eligible |
| 4 | `openMode` is on | Eligible, weakly |
| 5 | Otherwise | Not eligible |

`openMode` is off at deployment. With it off, a token is eligible only through rules 2 or 3.

## The verifier

The hook calls `verifier.isEligible(token)` with `staticcall` and a gas cap of 500,000. The result counts only when the call succeeds and returns exactly one 32 byte word equal to 1. Anything else, including a revert or running out of gas, counts as no.

`LaunchStageVerifier.isEligible(token)` never reverts. It returns true only when all of these hold:

1. `token.hook()` returns an address that is in the verifier's owner-approved set of launch hooks. The set holds `0x6b1216A40B65c83e9c9e18a562C446697B8cf8EC` at deployment.
2. `token.poolId()` returns a pool id, and `hook.poolKey(poolId)` returns a key whose hash equals that id and whose `hooks` field equals the hook.
3. `hook.poolConfig(poolId)` reports that the pool exists, and the launched side of the pool, which is the currency that is not the quote asset, is the token itself.
4. The pool's launch stage is between 2 and 4 inclusive.

Each external call has a gas cap: 30,000 for the token reads and 150,000 for the hook reads.

### Launch stages

| Stage | Meaning |
| --- | --- |
| 0 | Below the graduation line |
| 1 | Crossed, not confirmed yet |
| 2 | Graduated |
| 3 | LP crossed |
| 4 | LP active |

The launchpad documents that nothing steps a pool back from Graduated. The launchpad hook is not a proxy, so its code cannot change, and its registry only adds hooks.

### Why an approved hook set

The launchpad warns that a later hook generation may lay out its data differently. The verifier reads fixed positions in the returned data, so it only trusts hooks the owner has reviewed and approved. A new generation is rejected until the owner approves it with `setLaunchHook`. Tokens from a new generation can still be listed by hand in the meantime.

## What the quote check blocks

Step 3 stops two attacks. A fake token that points at someone else's pool fails because it is not the launched side of that pool. A quote asset of another launch, for example KNTQ or MONTRA, fails for the same reason when it appears as a quote.

## Lists and roles

| Role | Can do |
| --- | --- |
| Owner | Set pair assets, the fee grid, the verifier and `openMode`. Add and remove listers. Pause and unpause opening. Approve launch hooks in the verifier |
| Lister | List and unlist tokens in batches. Block and unblock tokens in batches. Pause opening. Cannot unpause |

A lister who lists a bad token has one effect: someone can open a pool for it. No funds are at risk unless someone chooses to provide liquidity there.

## Technical details

- `isEligible(token)` on the hook is the public view of this logic.
- Verifier-eligible tokens are not enumerable on chain. The listed set is, through `listedTokens(offset, limit)`. To find candidates, use the launchpad's own listing and confirm each token with `isEligible`.
- `LaunchStageVerifier.inspect(token)` returns `(found, hook, poolId, stage)` for diagnosis.

## Open questions

- How a new launchpad hook generation gets reviewed and approved, and by whom.
- Whether `openMode` should be removed from a future version. It is off at deployment.
