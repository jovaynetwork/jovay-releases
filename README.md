# Jovay Releases

English | [Chinese](./README-CN.md)

This repository is the official release entry point for Jovay chain release notes, upgrade manuals, and operations guides. As more Jovay modules are open sourced, this repository will centralize release notes, image versions, compatibility notes, and upgrade procedures.

## About Jovay

[Jovay](https://jovay.io/) is an Ethereum Layer 2 network built for real-world assets, applications, and users. It aims to provide high-performance, low-cost, developer-friendly blockchain infrastructure while remaining compatible with the Ethereum ecosystem. For more information, see the [Jovay official documentation](https://docs.jovay.io/guide/about-jovay) and the [Jovay Technical Whitepaper](https://docs.jovay.io/guide/whitepaper).

## Repository Map

The following repositories under the [jovaynetwork](https://github.com/jovaynetwork) organization are key public repositories related to the Jovay chain:

| Repository | Status | Description |
| --- | --- | --- |
| [jovay-releases](https://github.com/jovaynetwork/jovay-releases) | Public | Official Jovay chain release notes, upgrade manuals, and release documentation. |
| [jovay-docs](https://github.com/jovaynetwork/jovay-docs) | Public | Source repository for the official Jovay documentation, including user guides, developer guides, RPC node documentation, JSON-RPC APIs, contract documentation, and audit reports. |
| [whitepaper](https://github.com/jovaynetwork/whitepaper) | Public | Jovay whitepaper repository, covering Jovay's technical architecture, design goals, and core mechanisms. |
| [jovay-contracts](https://github.com/jovaynetwork/jovay-contracts) | Public | Jovay system contracts, including L1/L2 communication, Rollup, bridges, Mailbox, Gas Oracle, chain configuration, and TEE/ZK proof verification contracts. |
| [jovay-cli](https://github.com/jovaynetwork/jovay-cli) | Public | Jovay developer CLI for network configuration, wallet management, transaction submission, contract deployment, and DApp development workflows. |
| [jovay-relayer](https://github.com/jovaynetwork/jovay-relayer) | Public | Core middleware for the Jovay L2 Rollup, responsible for data aggregation, submission, and proof management between L1 and L2. |
| [jovay-examples](https://github.com/jovaynetwork/jovay-examples) | Public | Example projects, smart contract templates, and tutorials for building on Jovay. |
| [jovay-dapp](https://github.com/jovaynetwork/jovay-dapp) | Public | Entry point for Jovay DApp ecosystem submission, review, and showcase workflows. |
| [brand-kit](https://github.com/jovaynetwork/brand-kit) | Public | Official Jovay brand assets and brand guidelines, including logos, colors, typography, and visual usage guidance. |

## Coming Soon

The following modules are key Jovay chain infrastructure components that have not yet been open sourced under the `jovaynetwork` organization. Code, documentation, or release information for these modules will be disclosed progressively in future releases.

| Module | Description |
| --- | --- |
| `jovay-node` | Core Jovay node implementation, including execution, synchronization, RPC, storage, and networking capabilities. |
| TEE proving network | TEE proving components for the Jovay proving network, providing proof capabilities based on trusted execution environments. |
| ZK proving network | ZK proving components for the Jovay proving network, responsible for zero-knowledge proof generation and verification. |
| Sequencer / RPC node images | Runtime images and deployment configurations for Jovay nodes. Version upgrade instructions will be published in this repository. |

## Release Documents

Current and planned release documents include:

| Document | Description |
| --- | --- |
| [Jovay RPC Node 0.15.2 Upgrade Manual (Testnet)](https://github.com/jovaynetwork/jovay-releases/blob/release/0.15.2/upgrade/jovay-rpc-node-upgrade.md) | `0.15.2-rc1` digest, compatibility checks, verification, and recovery. Only for existing `l2-sequencer` RPC nodes with full caching disabled. Keep `l2-rpc` and full-cache nodes on their current images. |
| [Jovay RPC Node 0.15.1 Upgrade Manual](https://github.com/jovaynetwork/jovay-releases/blob/release/0.15.1/upgrade/jovay-rpc-node-upgrade.md) | Historical guide for `0.15.1-rc1` image replacement, verification, and rollback. |
| [Jovay RPC Node 0.15.0 Upgrade Manual](https://github.com/jovaynetwork/jovay-releases/blob/release/0.15.0/upgrade/jovay-rpc-node-upgrade.md) | Historical guide for image replacement, verification, the V30 activation boundary, and rollback constraints. |
| [Jovay RPC Node 0.14.0 Upgrade Manual](https://github.com/jovaynetwork/jovay-releases/blob/release/0.14.0/upgrade/jovay-rpc-node-upgrade.md) | Jovay RPC node v0.14.0 upgrade manual, covering image upgrade, restart, log observation, verification, and rollback procedures. |
| [Jovay RPC Node Deployment and Management Manual](https://github.com/jovaynetwork/jovay-docs/blob/main/guide/jovay-rpc-node.md) | Historical RPC node deployment and management manual. Future formal releases will be migrated gradually into this repository's release documentation structure. |

## Official Links

- Website: [https://jovay.io/](https://jovay.io/)
- Documentation: [https://docs.jovay.io/](https://docs.jovay.io/)
- GitHub Organization: [https://github.com/jovaynetwork](https://github.com/jovaynetwork)
- X: [@JovayNetwork](https://x.com/JovayNetwork)
- Telegram: [https://t.me/Jovay_Network](https://t.me/Jovay_Network)
- Discord: [https://discord.gg/vBxayT6SBw](https://discord.gg/vBxayT6SBw)
