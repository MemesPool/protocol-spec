<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MemesPool/brand/main/logo/lockup.svg">
    <img src="https://raw.githubusercontent.com/MemesPool/brand/main/logo/lockup-ink.svg" alt="Memes Pool" width="320">
  </picture>
</p>

<h3 align="center">Protocol Spec</h3>

<p align="center">The formal specification of Memes Pool: pool key rules, fee grid, eligibility, registry, admin powers, invariants and security considerations.</p>

<p align="center">
  <a href="LICENSE"><img alt="License: CC BY 4.0" src="https://img.shields.io/badge/license-CC%20BY%204.0-e2705a"></a>
  <a href="https://github.com/MemesPool/protocol-spec/actions/workflows/lint.yml"><img alt="CI" src="https://github.com/MemesPool/protocol-spec/actions/workflows/lint.yml/badge.svg"></a>
  <a href="https://elysium.kinetiq.xyz"><img alt="Chain: Elysium 99901" src="https://img.shields.io/badge/chain-Elysium%2099901-e2705a"></a>
  <img alt="Spec 1.0.0" src="https://img.shields.io/badge/spec-1.0.0-e2705a">
</p>

<p align="center">
  <a href="https://memespool.xyz">Website</a> ·
  <a href="https://memespool.xyz/docs">Docs</a> ·
  <a href="https://x.com/memespoolHQ">X</a> ·
  <a href="https://github.com/MemesPool">GitHub</a>
</p>

---

Specification for Memes Pool: a way for anyone to open a trading-fee pool for a graduated launchpad meme token on Elysium, with a fee from 0.3% to 3% in 0.1% steps, paired with HYPE, KNTQ or MONTRA. Pools are standard Uniswap v4 pools with a static fee. A hook that implements `beforeInitialize` only validates each pool once and records it in a registry.

> **Version 1.0.0.** This specification describes the contracts deployed on Elysium mainnet (chain id 99901). **The contracts have an [internal security review](https://github.com/MemesPool/audits) and no third-party audit yet.** Where the spec and the deployed bytecode differ, the bytecode is what runs. Please report any difference.

![Layered diagram of Memes Pool: Elysium at the base, the Uniswap v4 stack above it, the Memes Pool hook and verifier beside the PoolManager, and liquidity providers and traders on top](diagrams/hub.svg)

## What this repository is

The written design of Memes Pool: what a valid pool is, how a token becomes eligible, what the owner can and cannot do, which properties must always hold, and what can go wrong. It is meant to be read by liquidity providers who want to know what they are trusting, by integrators, and by reviewers who want to find mistakes.

Each document starts with a plain "In short" block, then gives the rules, then "Technical details", then lists "Open questions".

## Table of contents

| Doc | Topic |
| --- | --- |
| [00 Overview](docs/00-overview.md) | The problem, the idea, and the whole system on one page |
| [01 Architecture](docs/01-architecture.md) | Components, the open flow, what runs after a pool exists |
| [02 Pool keys](docs/02-pool-keys.md) | Key rules, fee grid, tick spacing, pair assets, validation order |
| [03 Eligibility](docs/03-eligibility.md) | Lists, the launch stage verifier, roles |
| [04 Registry](docs/04-registry.md) | Records, events, views, paging |
| [05 Liquidity and positions](docs/05-liquidity-and-positions.md) | Opening and seeding, managing positions, swaps, fees |
| [06 Admin and trust](docs/06-admin-and-trust.md) | What the owner and listers can and cannot do, trust assumptions |
| [07 Invariants](docs/07-invariants.md) | Properties that must always hold, and how they are tested |
| [08 Security considerations](docs/08-security-considerations.md) | Risks and mitigations, audit status |
| [09 Deployment](docs/09-deployment.md) | Addresses, configuration at deployment, how to verify |
| [Glossary](docs/glossary.md) | Terms used in the spec |
| [FAQ](docs/faq.md) | Common questions |

### Where to start

| If you are | Start with | Then |
| --- | --- | --- |
| New to Memes Pool | [00 Overview](docs/00-overview.md) and the [FAQ](docs/faq.md) | [Glossary](docs/glossary.md) for unfamiliar terms |
| An LP who wants to know what you would be trusting | [06 Admin and trust](docs/06-admin-and-trust.md) | [08 Security considerations](docs/08-security-considerations.md) |
| An integrator or frontend builder | [02 Pool keys](docs/02-pool-keys.md) | [04 Registry](docs/04-registry.md), [05 Liquidity and positions](docs/05-liquidity-and-positions.md) |
| Opening a pool | [05 Liquidity and positions](docs/05-liquidity-and-positions.md) | [08 Security considerations](docs/08-security-considerations.md) |
| A reviewer looking for mistakes | [01 Architecture](docs/01-architecture.md) | [07 Invariants](docs/07-invariants.md) and the [contracts](https://github.com/MemesPool/contracts) |

## At a glance

| | |
| --- | --- |
| Chain | Elysium, chain id 99901, gas in HYPE |
| Fee grid | 0.3% to 3.0%, 0.1% steps, 28 tiers, static fee |
| Tick spacing | `fee / 50` |
| Pair assets | HYPE (native), KNTQ, MONTRA |
| Eligibility | Graduated launchpad token, read on chain, or listed by hand |
| Hook | `beforeInitialize` only |
| Protocol fee | None |
| Admin | Can pause new pools and rescue stray funds. Cannot touch LP funds. Renounce disabled |

| Contract | Address |
| --- | --- |
| `FeeTierHook` | [`0x24DB6c3058E518Df626d07A79d7707Cbd804e000`](https://elysium.kinetiq.xyz/address/0x24DB6c3058E518Df626d07A79d7707Cbd804e000) |
| `LaunchStageVerifier` | [`0xaB249c3bf80027139f5318350E9bC6d33f12D7f3`](https://elysium.kinetiq.xyz/address/0xaB249c3bf80027139f5318350E9bC6d33f12D7f3) |

Changes to the design are proposed in the [MIPs repository](https://github.com/MemesPool/mips): [MIP-2](https://github.com/MemesPool/mips/blob/main/mips/mip-0002.md) records the fee grid, [MIP-3](https://github.com/MemesPool/mips/blob/main/mips/mip-0003.md) the pair assets and [MIP-4](https://github.com/MemesPool/mips/blob/main/mips/mip-0004.md) is a Draft about an optional protocol fee.

See the [changelog](CHANGELOG.md) for release history.

## Deployments

Elysium mainnet, chain id 99901, deployed on 2026-12-01. Both contracts are verified on Sourcify.

| Contract | Address | Source |
| --- | --- | --- |
| `FeeTierHook` | `0x24DB6c3058E518Df626d07A79d7707Cbd804e000` | [Sourcify](https://repo.sourcify.dev/99901/0x24DB6c3058E518Df626d07A79d7707Cbd804e000) |
| `LaunchStageVerifier` | `0xaB249c3bf80027139f5318350E9bC6d33f12D7f3` | [Sourcify](https://repo.sourcify.dev/99901/0xaB249c3bf80027139f5318350E9bC6d33f12D7f3) |

Pools use the official Uniswap v4 PoolManager (`0xE2e105d3F7209A9DA11f83cCf3E7398a753823F1`) and PositionManager (`0x1d1C51b9d07fD27d36412A2b66CC23D19Eb3E518`). `PoolRepricer` is not deployed. The full list, the configuration at deployment and commands to check it yourself are in [09 Deployment](docs/09-deployment.md). The deployment record is [`deployments/elysium.json`](https://github.com/MemesPool/contracts/blob/main/deployments/elysium.json) in the contracts repository.

## Security

The contracts have an internal security review, published in [MemesPool/audits](https://github.com/MemesPool/audits). It is a review by the Memes Pool team, not a third-party audit, and there is no third-party audit yet. The [full report](https://github.com/MemesPool/audits/blob/main/reports/2026-12-internal-review.md) covers the review period 2026-12-01 to 2026-12-02.

| Severity | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 1 |
| Low | 1 |
| Informational | 6 |

The Medium finding, MP-01, is that pool creation is permissionless, so the first caller chooses a pool's starting price (pool squatting). It is mitigated in the app: the app reads the pool state before opening or adding liquidity and blocks a pool whose price is off, and every mint carries tight amount maximums. The review notes the residual risk for integrators who skip these checks. See [08 Security considerations](docs/08-security-considerations.md).

## Diagrams

- [diagrams/hub.svg](diagrams/hub.svg): Memes Pool in layers

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Security reports go through [SECURITY.md](SECURITY.md). Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

## Links

- Website: https://memespool.xyz
- Docs: https://memespool.xyz/docs
- X: https://x.com/memespoolHQ
- GitHub: https://github.com/MemesPool
- Contracts: https://github.com/MemesPool/contracts
- SDK: https://github.com/MemesPool/sdk
- MIPs: https://github.com/MemesPool/mips
- Audits: https://github.com/MemesPool/audits
- Brand: https://github.com/MemesPool/brand

## License

Documentation in this repository is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE). The Memes Pool name and logo are covered separately in the [brand kit](https://github.com/MemesPool/brand).
