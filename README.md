# MPD Contracts (V1)

> **⚠️ This is a fork of [GMX Contracts](https://github.com/gmx-io/gmx-contracts)**

## About This Fork

This repository is a fork of GMX V1 contracts, modified to power **MPD DEX** a decentralized perpetual exchange with its own native token and tokenomics.

### What is MPD DEX?

MPD DEX is a decentralized exchange that enables:
- **Perpetual Trading**: Trade crypto assets with up to 100x leverage
- **Spot Trading**: Swap tokens with minimal price impact
- **Liquidity Provision**: Earn fees by providing liquidity to trading pools

### Modifications Overview

The following modifications will be made to adapt GMX V1 for MPD DEX:

| Component | Original (GMX) | Modified (MPD) |
|-----------|----------------|----------------|
| Governance Token | GMX | MPD (TBD) |
| LP Token | GLP | MPD-LP (TBD) |
| Fee Distribution | ETH/AVAX | Custom configuration |
| Staking Rewards | esGMX + Multiplier Points | Custom tokenomics |
| Branding | GMX | MPD DEX |

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        MPD DEX V1                           │
├─────────────────────────────────────────────────────────────┤
│  TOKENS                                                     │
│  ├── MPD Token (Governance & Fee Sharing)                   │
│  ├── MPD-LP Token (Liquidity Provider Token)                │
│  └── esMPD (Escrowed MPD for Staking Rewards)               │
├─────────────────────────────────────────────────────────────┤
│  CORE CONTRACTS                                             │
│  ├── Vault (Holds all pool assets)                          │
│  ├── Router (User entry point for trades)                   │
│  ├── PositionRouter (Leveraged position management)         │
│  ├── OrderBook (Limit orders)                               │
│  └── VaultPriceFeed (Oracle integration)                    │
├─────────────────────────────────────────────────────────────┤
│  STAKING & REWARDS                                          │
│  ├── RewardRouter (Stake/unstake management)                │
│  ├── RewardTracker (Track staking rewards)                  │
│  └── Vester (esMPD vesting logic)                           │
└─────────────────────────────────────────────────────────────┘
```

### Development Goals

1. **Token Replacement**: Deploy custom MPD governance token
2. **LP Token Creation**: Create MPD-LP token for liquidity providers
3. **Tokenomics Configuration**: Set up fee distribution and staking rewards
4. **Oracle Integration**: Configure Chainlink price feeds for supported assets
5. **Security**: Comprehensive testing and audit preparation

---

## Original GMX Documentation

Docs at https://gmxio.gitbook.io/gmx/contracts.

## Install Dependencies

If npx is not installed yet:
```bash
npm install -g npx
```

Install packages:
```bash
npm i
```

## Compile Contracts

```bash
npx hardhat compile
```

## Run Tests

```bash
npx hardhat test
```

---

## License

This project is forked from GMX under the original license terms. See [LICENSE](./LICENSE) for details.

## Attribution

This codebase is based on [GMX Protocol](https://gmx.io). All credit for the original implementation goes to the GMX team.
