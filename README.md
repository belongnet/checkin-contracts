# Belong.net

Smart contracts for **Belong CheckIn**, deployed on **BNB Smart Chain (BSC)**. Venues fund deposits and reward campaigns, customers check in and pay, and promoters are settled for verified visits. The contracts are compiled with Solidity 0.8.27 and built with Hardhat and Foundry.

## Supported Networks

- **BNB Smart Chain Mainnet** (Chain ID: 56): the production network for Belong CheckIn and the LONG token.
- **BNB Smart Chain Testnet** (Chain ID: 97): test deployments.

The Hardhat networks are `bsc` and `bsc_testnet`; see [`hardhat.config.ts`](./hardhat.config.ts) and [`utils/chain-ids.ts`](./utils/chain-ids.ts). Addresses of the earlier Token Gating deployments on other EVM networks are listed in [`docs/addresses.md`](./docs/addresses.md).

## Contract Addresses

| Contract              | BNB Smart Chain Mainnet (56)                 | BNB Smart Chain Testnet (97)                 |
| --------------------- | -------------------------------------------- | -------------------------------------------- |
| LONG token            | `0x9Eca8dedb4882BD694aea786C0Cbe770e70D52e3` | `0xeb837b0039e7F31f1d561D08f929eF89D884914C` |
| BelongCheckIn (proxy) | `0x7c9B7Bd047A244aa9526106C687Cd39c593346fE` | `0xa9F37a91532aa9747eD8Ed6D7196Fe6b31c6aF59` |
| Escrow                | `0x3E0F6a8CBF1f6f4F2488F9ca7a8EB95F8d14069f` | `0xB67c1951cB026e6af09cD8bcd533A58D3A6e8bC2` |
| Factory (proxy)       | `0xa46849C05470d16A87f39EA17cC4FfAa7a5962c8` | `0x90c7F2Cc827Ac089682b707F0CB2ae2c9856EC14` |
| Staking               | `0xDdc105A50056d18848d4b439ED4c54AdF7091927` | `0xd302CEc28dE1F3168e87AE59A3Ae0B1244a7243c` |
| LONG / USD price feed | `0xeC5c44DbB7DED54022195489Be98Fa7F731A63a1` | `0x540CE45E132893a1e14451ea82Ec2D63e3acaa51` |
| VenueToken            | `0x9b4B1FBEC66b6bB28d4581D5151950190914Be2A` | `0x49E563DfDd95d507c101cc9a88594179ef767A8b` |
| PromoterToken         | `0xa81E14Fa06D1E1CCDaD7a96247c394C1A7Ca2F69` | `0xa28D71Fc979796d390910557e6746411B1CC0b9D` |

The full deployment records, including implementations and linked libraries, are [`deployments/chainId-56.json`](./deployments/chainId-56.json) and [`deployments/chainId-97.json`](./deployments/chainId-97.json).

## Install Node.js, npm, yarn

- Download the LTS (Long Term Support) version for your operating system from [Node.js official website](https://nodejs.org/).

- Install this version.

- Verify `node.js` installation:

```shell
$ node -v
```

Example output:

```shell
$ v16.x.x or higher
```

- Verify `npm` installation:

```shell
$ npm -v
```

Example output:

```shell
$ v16.x.x or higher
```

- Install `yarn`:

```shell
$ npm install --global yarn
```

- Verify installation:

```shell
$ yarn -v
```

## HardHat Usage

Check [HardHat guide](./docs/guides/HardHat.md).

## Foundry Usage

Check [Foundry guide](./docs/guides/Foundry.md).

## Project Overview

Belong now ships two major product lines:

- **Belong CheckIn (v2 platform)** — on-chain venue deposits, customer check-ins, and promoter settlements coordinated by `contracts/v2/platform/BelongCheckIn.sol`. It relies on Escrow, Staking, and tiered fee tables to handle deposit fees, promoter rewards, and buyback/burn flows. Generated contract docs live under [`docs/contracts/v2/platform`](./docs/contracts/v2/platform), and customer/promoter/venue flows are covered in the external docs at [belongnet/docs](https://github.com/belongnet/docs/tree/main/content/3.belong-checkin).
- **Token Gating platform** — tooling for membership collections, referral codes, and ERC-2981 royalty routing. See [`docs/guides/TokenGatingOverview.md`](./docs/guides/TokenGatingOverview.md) for the complete reference.

## Documentation Index

### Token Gating Platform

- Deployment guide: [`docs/guides/TokenGatingGuide.md`](./docs/guides/TokenGatingGuide.md).
- High-level narrative: [`docs/guides/TokenGatingOverview.md`](./docs/guides/TokenGatingOverview.md).
- API docs for V1 contracts live under [`docs/contracts/v1`](./docs/contracts/v1) (Factory, ReceiverFactory, ReferralSystem, NFT, RoyaltiesReceiver, and supporting structs).
- Utility modules supporting the factory flow are covered in [`docs/contracts/v1/utils`](./docs/contracts/v1/utils) and [`docs/contracts/utils`](./docs/contracts/utils).
- Interface references for downstream integrations reside in [`docs/contracts/interfaces`](./docs/contracts/interfaces).

### Belong CheckIn Platform (V2)

- Deployment guide: [`docs/guides/BelongCheckInGuide.md`](./docs/guides/BelongCheckInGuide.md).
- Platform overview: [`docs/guides/BelongCheckinOverview.md`](./docs/guides/BelongCheckinOverview.md).
- Core contract reference: [`docs/contracts/v2/platform/BelongCheckIn.md`](./docs/contracts/v2/platform/BelongCheckIn.md).
- Platform Factory wiring: [`docs/contracts/v2/platform/Factory.md`](./docs/contracts/v2/platform/Factory.md).
- Shared structs and enums: [`docs/contracts/v2/Structures.md`](./docs/contracts/v2/Structures.md).
- Signature requirements primer: [`docs/guides/BelongCheckinSignatures.md`](./docs/guides/BelongCheckinSignatures.md).
