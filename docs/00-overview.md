# 00 Overview

> Version 1.0.0. Describes the deployed Memes Pool contracts on Elysium (chain id 99901). The contracts have an internal review and no third-party audit yet.

## In short

Memes Pool lets anyone open a trading-fee pool for a graduated launchpad meme token on Elysium. The opener picks a fee from 0.3% to 3% in 0.1% steps and pairs the token with HYPE, KNTQ or MONTRA. The pool is a standard Uniswap v4 pool with a static fee. Liquidity providers hold ordinary v4 PositionManager NFTs and earn the whole fee. There is no protocol fee.

Memes Pool adds two small contracts to Uniswap v4: a hook that checks a pool once, when it is created, and a verifier that decides whether a token has graduated from its launchpad.

## The problem

A meme token that has graduated from its launchpad trades in one pool at one fee. Anyone who wants to provide liquidity at a different fee, or earn from a different pair, has no shared and trusted place to do it. Opening a v4 pool is permissionless, so without rules the same token ends up with pools at arbitrary fees, arbitrary tick spacings and arbitrary pair assets, and nobody can tell which ones are real.

## The idea

- One shared hook defines what a valid Memes Pool pool is: a static fee on a fixed grid, the tick spacing that goes with it, an allowed pair asset and an eligible token.
- The hook records every pool it accepts in an on-chain registry, so a frontend or an indexer can list them without scanning logs.
- The hook acts once. After a pool exists, swaps, liquidity changes and fee collection go straight through the PoolManager and never touch the hook.
- Eligibility is read from the chain. A verifier contract reads the launchpad hook directly and accepts a token only when its pool has reached a graduated stage.

## What is in the system

| Part | Role | Spec |
| --- | --- | --- |
| `FeeTierHook` | Gating hook and registry. Implements `beforeInitialize` only | [02](02-pool-keys.md), [04](04-registry.md) |
| `LaunchStageVerifier` | Reads the launchpad to decide if a token has graduated | [03](03-eligibility.md) |
| Uniswap v4 | PoolManager, PositionManager, Universal Router, StateView. Unmodified | [05](05-liquidity-and-positions.md) |
| `PoolRepricer` | Optional periphery in the contracts repository. Not deployed | [08](08-security-considerations.md) |

## What it is not

- Not a new AMM. Pricing, swaps and liquidity are Uniswap v4.
- Not a custodian. The hook holds no pool funds and LP positions are NFTs owned by the LPs.
- Not a launchpad. It only reads one.
- Internal review only, no third-party audit yet. See [08](08-security-considerations.md).

## Reading order

Overview, then [01 Architecture](01-architecture.md), then [02 Pool keys](02-pool-keys.md). Read [06 Admin and trust](06-admin-and-trust.md) and [08 Security considerations](08-security-considerations.md) before you provide liquidity.

## Open questions

- Whether admin keys move behind a multisig or a timelock. Not decided.
- Whether a future version adds an optional protocol share. See [MIP-4](https://github.com/MemesPool/mips/blob/main/mips/mip-0004.md), a Draft.
