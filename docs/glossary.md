# Glossary

> Version 1.0.0.

## In short

Plain definitions of terms used in the spec, in alphabetical order.

## Terms

**Block list.** Tokens that can never be eligible, whatever the other rules say. Managed by listers and the owner.

**Elysium.** The Kinetiq L2 for the Hyperliquid ecosystem. It settles to HyperEVM and uses HYPE for gas. Chain id 99901.

**Eligible token.** A token that may have a pool opened. See [03](03-eligibility.md).

**Fee tier.** One of the allowed static fees. The deployed grid has 28 tiers from 0.3% to 3.0%.

**Fee pips.** The fee unit used by Uniswap v4: hundredths of a basis point. 3000 pips is 0.3%.

**FeeTierHook.** The Memes Pool hook and registry. It implements `beforeInitialize` only.

**Graduated.** A launchpad token whose pool has reached stage 2, 3 or 4. See [03](03-eligibility.md).

**Hook.** A Uniswap v4 contract the PoolManager calls at defined points of a pool's life. Which points it is called at is encoded in the low bits of its address.

**HYPE.** The gas token of Elysium. Pools use native HYPE, the zero address, not WHYPE.

**KNTQ.** The Kinetiq governance token, `0xe45a355d9e9cAd2aD85F2d03E3eE3102A036acF0`. A pair asset.

**Launch stage.** The launchpad's record of how far a token's pool has progressed. Stages 2 to 4 count as graduated.

**LaunchStageVerifier.** The contract that reads launch stages from the launchpad hook. See [03](03-eligibility.md).

**Lister.** An account that can list and block tokens and pause opening. Set by the owner.

**MIP.** A Memes Pool Improvement Proposal, a public design document that proposes one change. See the [mips repository](https://github.com/MemesPool/mips).

**MONTRA.** A graduated launchpad token, `0x063F7Cc5339f92a5FD7BaF3D22233044FdA1F327`. A pair asset.

**Open mode.** A switch that makes any token with a valid pair weakly eligible. Off at deployment.

**Pair asset.** One of HYPE, KNTQ or MONTRA. At least one side of every Memes Pool pool is a pair asset.

**Pool id.** `keccak256(abi.encode(key))`.

**Pool key.** The five fields that identify a Uniswap v4 pool: two currencies, fee, tick spacing and hook.

**PoolManager.** The Uniswap v4 core contract that holds all pools.

**PositionManager.** The Uniswap v4 periphery contract that mints position NFTs and modifies liquidity.

**Registry.** The hook's on-chain list of pools it accepted. See [04](04-registry.md).

**Squatting.** Initializing a valid pool key first at a bad price, to block others from opening that tier at the right price.

**Static fee.** A fee fixed in the pool key for the life of the pool, as opposed to a dynamic fee.

**Tick spacing.** The spacing between usable ticks. In Memes Pool it is the fee divided by 50.

**Token.** In Memes Pool, the meme token side of a pool, as opposed to the pair asset.

**WHYPE.** Wrapped HYPE, `0xbA876237B0F021A6c6D852d6c26E107997cC5E81`. Not a pair asset.
