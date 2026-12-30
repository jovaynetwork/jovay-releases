# Jovay RPC 节点 v0.15.1 升级手册

[English](./jovay-rpc-node-upgrade.md) | 中文

本手册适用于从 v0.15.0 升级到 `0.15.1-rc1` 的标准外部 RPC 节点。节点需已运行 `linux/amd64` 版 `l2-rpc`。沿用原镜像仓库，只升级 RPC 服务。

> **保留全量状态 KV 缓存（全缓存）。** 本流程仅适用于原地升级现有 `l2-rpc` 节点。镜像系列不同、未启用全缓存，或节点角色、实际缓存模式、磁盘布局任一项未核实时，停止并保留原部署。不要在现有账本上切换镜像系列或更改缓存模式。

## Release Information

本版加强了类型化交易的 `yParity`、签名标量和 EIP-2 低 `s` 校验，拒绝无效签名，并在恢复交易池时跳过无效的持久化交易。Relayer 在 Batch 编码时保留历史 `yParity` 原值。MODEXP 改进了超长输入处理，在 Spec 31 下执行 EIP-7823 和 EIP-7883 的 Osaka 规则。执行测试覆盖 L2 回执、L1 批次提交与 TEE 验证。

| Item | Value |
| --- | --- |
| 适用范围 | 标准外部 RPC 节点 |
| Product Version | v0.15.1 |
| Build Version | `0.15.1-rc1` |
| Image | `jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.15.1-rc1` |
| Digest | `sha256:428a7ec1ab132f98e7352d34d30cf742d3d3e4cb38cfdb53392d8f68e27bb628` |
| OS / Architecture | `linux/amd64` |

## Verify the Public Image Digest

在拉取镜像或修改部署前，查询上表指定标签的外仓 manifest。

```bash
docker buildx imagetools inspect jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.15.1-rc1
```

逐字比对顶层 `Digest` 和表内完整摘要。**查询失败、摘要缺失或不一致时立即停止。** 本地镜像 ID、配置摘要或其他仓库的摘要均不能代替本次核验。

## Upgrade Impact

逐台升级 RPC 节点，确保其余节点能在单台停机期间承接流量。保留现有账本、创世配置、节点身份及 `data/`、`log/`、`conf/` 挂载。不要清空数据目录、替换快照或修改 `conf/VERSION`。

标准 RPC 节点无需迁移本地数据库或合约。保留现有状态派生和 L1 消息配置。更换镜像不会改变链上协议排期。Spec 31 激活属于独立的网络操作。继续之前请先阅读[回滚限制](#rollback)。

## Prerequisites

以下示例在原部署目录中执行，使用 Bash、Docker Compose v2、`curl` 和 `jq`，假定 `rpc-node` 服务仅有一个容器 `jovay-rpc`。请全程使用实际名称，沿用原 Compose 项目、文件顺序和环境参数。任一命令失败或出现无法解释的差异，立即停止。

```bash
docker compose ps rpc-node
docker inspect --format '{{.Config.Image}} {{.Image}} {{.State.Status}}' jovay-rpc
docker image inspect --format '{{json .RepoDigests}}' "$(docker inspect --format '{{.Image}}' jovay-rpc)"
docker inspect --format '{{range .Mounts}}{{println .Source .Destination .RW}}{{end}}' jovay-rpc
```

| 检查项 | 必须满足的条件 |
| --- | --- |
| 节点角色 | 确认该节点只提供 RPC 服务。出块、备机或状态派生角色需使用各自的升级流程。不能根据服务名称推断角色或缓存模式。 |
| 镜像系列 | 核对运行中的镜像 ID 与原仓库摘要的对应关系，仅继续处理已核实的 `linux/amd64` 版 `l2-rpc` 节点。 |
| 缓存模式 | `l2-rpc` 模板默认将 `mygrid_client_enable_full_state_kv_db` 设为 `true`。挂载文件可能覆盖镜像默认值，须核对当前和目标部署的实际生效值均为 `true`。 |
| 数据布局 | 确认两套配置的账本路径和所有数据路径均指向相同的原有卷。逐一核对独立磁盘、读写权限和实际路径下的原始启动标记。 |

比对当前卷来源、容器内目标路径与拟用 Compose 配置。下表列出标准部署的挂载关系。保留已有的自定义挂载和分盘，包括全量状态 KV 数据库。任何路径指向空卷或其他卷时立即停止。

| 现有宿主机路径 | 标准容器路径 |
| --- | --- |
| `data/` | `/opt/l2_deploy/light/data` |
| `log/` | `/opt/l2_deploy/light/log` |
| `conf/` | `/opt/l2_deploy/conf` |
| `conf/VERSION` | `/opt/l2_deploy/bin/VERSION` |

核对挂载的输入文件与启动后生成的运行配置。以下示例使用标准路径，自定义布局应以进程实际读取的文件为准。演练和重建后都要复查。缺失 `.first_run_completed` 可能触发新账本初始化。**实际路径缺少原始标记时立即停止，禁止手动补造。**

```bash
docker exec jovay-rpc jq -e '.config.mygrid.expert_flags.mygrid_client_enable_full_state_kv_db == true' /opt/l2_deploy/conf/mygrid.conf.json
docker exec jovay-rpc jq -e '.config.mygrid.expert_flags.mygrid_client_enable_full_state_kv_db == true' /opt/l2_deploy/light/conf/mygrid.conf.json
docker exec jovay-rpc sh -ec 'test -f "${MYGRID_PLACEMENT_DIR:?}/${MYGRID_PROJECT_DATA_PATH:?}/.first_run_completed"'
```

记录原镜像摘要、配置、挂载、稳定高度和区块哈希。安全备份 Compose 文件及配置，准备覆盖全部数据卷的一致恢复点。按[升级后检查](#post-upgrade-checks)确认当前节点健康且高度持续增长。

## Upgrade Steps

### 1. Pull the pinned image and rehearse

仅在上述检查全部通过后，按 manifest 摘要拉取镜像。平台必须为 `linux/amd64`。记录本地镜像 ID，供启动后核对。

```bash
IMAGE='jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc@sha256:428a7ec1ab132f98e7352d34d30cf742d3d3e4cb38cfdb53392d8f68e27bb628'
docker pull --platform linux/amd64 "$IMAGE"
docker image inspect --format '{{.Os}}/{{.Architecture}} {{.Id}}' "$IMAGE"
```

先在起始版本、缓存模式、磁盘布局均相同的隔离副本上演练以下步骤。副本不得接入业务流量或访问在线节点的卷。验证历史读取、追块、冷启动和恢复。**演练或恢复验证未完成时停止。**

### 2. Pin the RPC service image

在原 `docker-compose.yml` 或等效 Compose 配置文件中仅修改目标服务的 `image` 字段。以下片段仅展示修改位置，保留其余配置，包括所有挂载和优雅退出等待时间。

```yaml
services:
  rpc-node:
    image: jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc@sha256:428a7ec1ab132f98e7352d34d30cf742d3d3e4cb38cfdb53392d8f68e27bb628
```

```bash
docker compose config --quiet
docker compose config --images rpc-node
```

解析得到的 RPC 镜像必须与固定摘要引用完全一致。核对宿主机路径、挂载目标、权限和启动路径与原记录一致。若其他服务或配置有变化，摘流前停止。

### 3. Drain and stop one node

将该节点从流量入口摘除，等待在途请求结束，记录最后一个稳定块。按演练验证过的方式让进程正常退出。

```bash
docker compose stop rpc-node
docker inspect --format '{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}' jovay-rpc
```

确认容器正常退出，状态与演练时一致（例如 `exited 0 false`），且原进程已释放数据库。超时、被强制终止或无法确认数据库占用情况时停止。禁止两个进程同时打开同一数据库。

### 4. Recreate only the RPC service

启动前再次核对各数据盘和启动标记，继续保持摘流。

```bash
docker compose up -d --no-deps --no-build --pull never rpc-node
docker compose ps rpc-node
docker inspect --format '{{.Config.Image}} {{.Image}} {{.RestartCount}}' jovay-rpc
docker logs --tail 100 jovay-rpc
```

核对容器的镜像引用和镜像 ID 与第 1 步一致。复查启动后生成的配置、缓存模式、挂载和节点身份。确认出现 `App Initialize succeed`，并检查 `log/profile.log` 中 `Tag: UpdateStableBlock` 的高度持续增长。若节点开始初始化新账本、反复重启或报告存储错误，立即停止该节点，保持隔离。

## Post-upgrade Checks

使用本机 HTTP 直连地址和同一网络上的独立可信参考节点。将 `PEER_RPC` 设为参考节点的 URL，根据网络配置设置十六进制的 `EXPECTED_CHAIN_ID`（例如 Jovay Testnet 为 `0x1ed1bf`）。在同一 Bash 会话内执行以下两段示例。第一段依次输出本机和参考节点的链 ID、最新高度和安全高度。报错或缺少结果时立即停止。

```bash
NODE_RPC='http://127.0.0.1:18100/'
jovay_check_rpc() {
  curl -fsS --max-time 10 -H 'Content-Type: application/json' --data "$2" "$1" |
    jq -ce 'if .error or .result == null then error("RPC check failed") else .result end'
}
(
  set -eo pipefail
  for endpoint in "$NODE_RPC" "${PEER_RPC:?Set the trusted peer URL}"; do
    jovay_check_rpc "$endpoint" '{"jsonrpc":"2.0","id":1,"method":"eth_chainId","params":[]}' |
      jq -er --arg chain "${EXPECTED_CHAIN_ID:?Set the expected chain ID}" 'if . == $chain then . else error("Wrong chain ID") end'
    jovay_check_rpc "$endpoint" '{"jsonrpc":"2.0","id":2,"method":"eth_blockNumber","params":[]}' |
      jq -er 'select(test("^0x[0-9a-fA-F]+$"))'
    jovay_check_rpc "$endpoint" '{"jsonrpc":"2.0","id":3,"method":"eth_getBlockByNumber","params":["safe",false]}' |
      jq -er '.number | select(test("^0x[0-9a-fA-F]+$"))'
  done
)
```

两端链 ID 均须与 `EXPECTED_CHAIN_ID` 相同。重复查询确认节点追平。取两端 **safe** 高度中的较低值，将带 `0x` 前缀的十六进制高度赋给 `HEIGHT`。在两端查询这一固定高度。

```bash
(
  set -eo pipefail
  request=$(jq -cn --arg h "${HEIGHT:?Set a shared safe block height}" \
    '{jsonrpc:"2.0",id:4,method:"eth_getBlockByNumber",params:[$h,false]}')
  for endpoint in "$NODE_RPC" "${PEER_RPC:?}"; do
    jovay_check_rpc "$endpoint" "$request"
  done | jq -se --arg h "$HEIGHT" '
    map({number,hash,parentHash,stateRoot,transactionsRoot,receiptsRoot}) |
    if length == 2 and .[0] == .[1] and .[0].number == $h and
       (.[0] | del(.number) | all(.[]; type == "string" and test("^0x[0-9a-fA-F]{64}$")))
    then .[0] else error("Missing or mismatched block data") end'
)
```

1. 两端块号均等于 `HEIGHT` 且区块哈希、父块哈希、状态根、交易根、回执根五项均一致时，命令输出一组比对结果。对停机前记录的最后一个稳定块和重启后新增的稳定块分别复核。仅高度增长不能通过验收。
2. 与参考节点比对历史余额、类型化交易字段（包括 `yParity`）和交易回执。验证 WebSocket 订阅能重新连接且节点能持续响应请求。
3. 全部检查通过后逐步恢复流量。观察 RPC 错误、延迟、重启次数和同步状态，至少持续五分钟并覆盖一个完整服务周期，再处理下一台。

## Rollback

若启动失败、同步停滞、任一比对失败或 RPC 错误增多，暂停后续升级。将异常节点摘流，保留日志、数据、配置差异及最后一致的区块。

> **Spec 31 一经登记，即使尚未激活，也禁止回退到 v0.15.0 或更早版本。** 如登记交易仍在处理中或排期无法确认，保持节点隔离并联系 Jovay 团队。恢复版本必须同时兼容当前和已排期的协议规则。

- 若变更尚未生效，原进程仍健康且符合协议要求，恢复备份的 Compose 配置并核对运行镜像。
- 仅在协议允许且恢复演练通过时，停止新容器并确认进程退出，按记录的**原镜像摘要**恢复镜像及配套配置。只有能证明没有新写入，或已用旧版本在新数据副本上通过读写、冷启动、追块和同高比对，才可复用原卷。
- 如果数据兼容性不明确，保留原盘。在隔离环境的独立卷上恢复已验证的恢复点并重新同步，或使用兼容版本向前修复。禁止清空账本或让另一个进程同时使用原卷。

确认允许回滚后，仅为 `rpc-node` 恢复原 `l2-rpc` 镜像及配套配置，镜像按记录的原仓库摘要固定。复核解析出的摘要和挂载，按单服务流程启动并完成全部[升级后检查](#post-upgrade-checks)，通过后再恢复流量。

## Troubleshooting

| 现象 | 处理方法 |
| --- | --- |
| 无法查询 manifest 或摘要不一致 | 核对仓库访问权限和完整标签。摘要核实前保留原镜像。 |
| 意外初始化或循环重启 | 停止异常节点。对照备份核查启动标记、磁盘挂载、文件属主及生成配置。 |
| 高度停滞或同高区块根不一致 | 保持摘流。结合最后一致区块核查 `log/profile.log` 和 `log/aldaba.log`，检查对等节点连通性，并按上文回滚条件处理。 |
