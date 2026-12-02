# 08 Security considerations

> Version 1.0.0. Internal review only, no third-party audit yet. Do not rely on these contracts for funds you cannot afford to lose.

## In short

The contracts are small and have one hook callback, but they have had an internal review only, not a third-party audit. The main risks for users are not in the hook: they are price at open, squatted pools, thin liquidity and token behaviour. This page lists them with the mitigation for each.

## Audit status

The contracts have an internal security review, published in [MemesPool/audits](https://github.com/MemesPool/audits). It was done by the Memes Pool team, so it is not an independent audit, and no third-party audit has been published yet. The contracts are also covered by unit, fuzz, invariant and fork tests, which are not a substitute for an audit. If a third-party audit is published, it will be linked from the [contracts repository](https://github.com/MemesPool/contracts).

Result of the internal review: 0 Critical, 0 High, 1 Medium, 1 Low and 6 Informational findings. The Medium finding, MP-01 (pool squatting), is mitigated in the app, as described under risk 2 below. The [report](https://github.com/MemesPool/audits/blob/main/reports/2026-12-internal-review.md) has the details.

## Risks and mitigations

### 1. Price at open

The opener sets the starting price. If the pool already exists when the opener's transaction runs, `initializePool` inside `PositionManager.multicall` does not revert: it returns `type(int24).max`. The opener's mint then runs at the other party's price.

**Mitigation.** Always pass tight `amount0Max` and `amount1Max` on `MINT_POSITION`. If the price moved, the mint reverts and nothing is lost. The fork tests cover this.

### 2. Squatting

Anyone can initialize a compliant key first at a bad price. This blocks that tier for that token and pair until the price is fixed. It is a nuisance, not a loss of funds.

**Mitigation.**

- Before opening or adding liquidity, read the pool with StateView `getSlot0(poolId)`. A non-zero price means the pool exists. If the price differs from the intended price by more than a small tolerance, block the action and tell the user.
- The contracts repository contains `PoolRepricer`, an optional periphery that moves an empty pool to a target price for free, because a swap against zero liquidity costs nothing. **It is not deployed.** The chosen approach is to block squatted and off-market pools in the frontend, with tight maximums on every mint.

### 3. Token behaviour

Fee-on-transfer and rebasing tokens break LP accounting in any v4 pool. Launchpad tokens are documented as having neither. A lister MUST NOT list a token with such behaviour.

### 4. Low liquidity

A thin pool at a 3% fee is easy to move. This is market risk, not contract risk. A pool being registered says nothing about its depth.

### 5. Launchpad hook upgrades

A new launchpad hook generation is not recognised until the owner approves it in the verifier. The safe default is to reject. Tokens from a new generation can be listed by hand in the meantime.

### 6. Uniswap protocol fee

Uniswap governance controls the v4 core protocol fee. Memes Pool does not. If it is turned on for a pool, LPs earn the fee minus that share.

### 7. Admin powers

The owner can pause new pools, change the rules for future pools and rescue funds sent to the contracts by mistake. The owner cannot touch existing pools or LP funds. At deployment the owner is a single externally owned account. See [06](06-admin-and-trust.md).

### 8. Origin is informational

`tx.origin` is recorded in `PoolOpened` for information. It is never used for authorization.

### 9. Owner key loss

`renounceOwnership` is disabled, so ownership cannot be burned by mistake. If the owner key is lost, the rules for future pools freeze as they are, and existing pools are unaffected.

### 10. Frontend trust

The registry and the hook protect the rules of creation. They do not protect a user from a malicious frontend that builds a bad transaction. Check the transaction in your wallet. The [SDK](https://github.com/MemesPool/sdk) is open source so the encodings can be reviewed.

## Reporting a vulnerability

Send a direct message to [@memespoolHQ](https://x.com/memespoolHQ) on X. See [SECURITY.md](../SECURITY.md).

## Open questions

- A public audit, and which parts it should cover first.
- An on-chain tripwire for the Uniswap protocol fee, so a frontend can warn when it turns on.
