# FAQ

> Version 1.0.0. Internal review only.

## In short

Short answers to common questions. Each links to the document with the full rule.

## Questions

**Who can open a pool?** Anyone, for an eligible token. See [03](03-eligibility.md).

**Which tokens are eligible?** Tokens that have graduated from the supported launchpad, read on chain, and tokens a lister has added by hand. A blocked token is never eligible.

**Which fees are available?** 0.3% to 3.0% in 0.1% steps, 28 tiers. See [02](02-pool-keys.md).

**Which assets can I pair with?** Native HYPE, KNTQ and MONTRA. Not wrapped HYPE.

**Why is tick spacing tied to the fee?** Higher fee pools are for more volatile assets, so they get a wider spacing. The rule is `fee / 50`.

**Is there a protocol fee?** No. LPs earn the whole LP fee. Uniswap governance controls a separate v4 protocol fee, which Memes Pool does not control. See [05](05-liquidity-and-positions.md).

**Do I get a receipt token for my liquidity?** You get a standard Uniswap v4 position NFT from the PositionManager. There is no wrapper token.

**Can the owner take my liquidity?** No. The owner can pause new pools and change the rules for future pools. See [06](06-admin-and-trust.md).

**Can the owner change my pool's fee or pause trading?** No. The fee is part of the pool key, and the hook has no swap callbacks.

**What if someone opens my pool first at a bad price?** Use tight amount maximums so your mint reverts, and check the live price before you act. See [08](08-security-considerations.md).

**Can I open two pools for the same token and pair?** Yes, at different fee tiers. Each tier is a separate pool, which splits liquidity, so pick a tier with care.

**Is it audited?** No. See [08](08-security-considerations.md).

**Where are the contracts?** [09](09-deployment.md).

**How do I propose a change?** Open an idea issue, then write a [MIP](https://github.com/MemesPool/mips).

## Open questions

- None.
