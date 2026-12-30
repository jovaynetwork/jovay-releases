# Jovay Releases

本仓库用于发布 Jovay 链相关的正式版本说明、升级手册和运维指引。随着 Jovay 链各模块逐步开源，本仓库也会作为版本发布入口，集中索引 release note、镜像版本、兼容性说明和升级步骤。

## About Jovay

[Jovay](https://jovay.io/) 是面向真实世界资产、应用和用户的 Ethereum Layer 2 网络，目标是在保持 Ethereum 生态兼容性的同时，提供高性能、低成本且对开发者友好的链上基础设施。更多介绍可参考 [Jovay 官方文档](https://docs.jovay.io/guide/about-jovay) 和 [Jovay Technical Whitepaper](https://docs.jovay.io/guide/whitepaper)。

## Repository Map

以下是 [jovaynetwork](https://github.com/jovaynetwork) organization 下与 Jovay 链相关的主要公开仓库：

| Repository | Status | Description |
| --- | --- | --- |
| [jovay-releases](https://github.com/jovaynetwork/jovay-releases) | Public | Jovay 链正式版本发布、升级手册和 release 文档入口。 |
| [jovay-docs](https://github.com/jovaynetwork/jovay-docs) | Public | Jovay 官方文档源码，包含用户指南、开发者指南、RPC 节点文档、JSON-RPC API、合约说明、审计报告等内容。 |
| [whitepaper](https://github.com/jovaynetwork/whitepaper) | Public | Jovay 链白皮书仓库，用于介绍 Jovay 的技术架构、设计目标和核心机制。 |
| [jovay-contracts](https://github.com/jovaynetwork/jovay-contracts) | Public | Jovay 链系统合约仓库，包含 L1/L2 通信、Rollup、跨链桥、Mailbox、Gas Oracle、链配置、TEE/ZK 证明验证等核心合约。 |
| [jovay-cli](https://github.com/jovaynetwork/jovay-cli) | Public | Jovay 开发者命令行工具，用于网络配置、钱包管理、交易发送、合约部署和 DApp 开发辅助。 |
| [jovay-relayer](https://github.com/jovaynetwork/jovay-relayer) | Public | Jovay L2 Rollup 的核心中间件，负责 L1/L2 之间的数据聚合、提交和证明管理等流程。 |
| [jovay-examples](https://github.com/jovaynetwork/jovay-examples) | Public | Jovay 示例工程、智能合约模板和教程集合，帮助开发者快速在 Jovay 上构建应用。 |
| [jovay-dapp](https://github.com/jovaynetwork/jovay-dapp) | Public | Jovay DApp 生态提交、审核和展示入口。 |
| [brand-kit](https://github.com/jovaynetwork/brand-kit) | Public | Jovay 官方品牌资产和品牌使用指南，包括 logo、色彩、字体和视觉规范。 |

## Coming Soon

以下模块是 Jovay 链的关键基础设施，当前尚未在 `jovaynetwork` organization 下开源。相关代码、文档或发布说明将在后续版本中逐步披露，敬请期待。

| Module | Description |
| --- | --- |
| `jovay-node` | Jovay 链节点核心实现，包含执行、同步、RPC、存储和网络等节点能力。 |
| TEE proving network | Jovay 证明网络中的 TEE 证明相关组件，用于提供可信执行环境下的证明能力。 |
| ZK proving network | Jovay 证明网络中的 ZK 证明相关组件，用于生成和验证零知识证明。 |
| Sequencer 部署 | 下方的外部 RPC 节点手册不适用于出块节点。 |

## RPC 节点发布说明 (v0.15.2-rc1, Testnet)

本次 Testnet 更新修复 WebSocket 日志重复推送，统一订阅和回执中的 `logIndex`，并改进交易池启动流程，限制在途 RPC 请求的数量和总大小。

| 项目 | 内容 |
| --- | --- |
| 镜像 | `jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.15.2-rc1` |
| Manifest 摘要 | `sha256:c23f6bb0061f372e879bad8c5a7027fa94179f0498cc553fb484b76625a8992d` |
| 平台 | `linux/amd64` |

标准外部 RPC 节点应沿用 `l2-rpc` 镜像系列，保留全量状态 KV 缓存（全缓存）及全部数据、日志和配置挂载。节点角色、缓存模式或磁盘布局不同或无法核实时，保留原部署。

## Release Documents

当前仓库已有或规划中的版本文档包括：

| Document | Description |
| --- | --- |
| [Jovay RPC 节点 0.15.2 升级手册（Testnet）](https://github.com/jovaynetwork/jovay-releases/blob/release/0.15.2/upgrade/jovay-rpc-node-upgrade-cn.md) | 升级前核对 `0.15.2-rc1` 摘要，检查全缓存、挂载、恢复方案和 Spec 31 回滚限制。 |
| [Jovay RPC 节点 0.15.1 升级手册](https://github.com/jovaynetwork/jovay-releases/blob/release/0.15.1/upgrade/jovay-rpc-node-upgrade-cn.md) | 历史手册，包含 `0.15.1-rc1` 镜像替换、升级验证和回滚流程。 |
| [Jovay RPC 节点 0.15.0 升级手册](https://github.com/jovaynetwork/jovay-releases/blob/release/0.15.0/upgrade/jovay-rpc-node-upgrade-cn.md) | 历史手册，包含镜像替换、升级验证、V30 激活边界和回滚约束。 |
| [Jovay RPC Node 0.14.0 Upgrade Manual](https://github.com/jovaynetwork/jovay-releases/blob/release/0.14.0/upgrade/jovay-rpc-node-upgrade-cn.md) | Jovay RPC 节点 0.14.0 升级手册，说明镜像升级、重启、日志观察和回滚流程。 |
| [Jovay RPC Node Deployment and Management Manual](https://github.com/jovaynetwork/jovay-docs/blob/main/guide/jovay-rpc-node.md) | 历史 RPC 节点部署和管理文档，后续正式版本发布会逐步迁移到本仓库的 release 文档体系中。 |

## Official Links

- Website: [https://jovay.io/](https://jovay.io/)
- Documentation: [https://docs.jovay.io/](https://docs.jovay.io/)
- GitHub Organization: [https://github.com/jovaynetwork](https://github.com/jovaynetwork)
- X: [@JovayNetwork](https://x.com/JovayNetwork)
- Telegram: [https://t.me/Jovay_Network](https://t.me/Jovay_Network)
- Discord: [https://discord.gg/vBxayT6SBw](https://discord.gg/vBxayT6SBw)
