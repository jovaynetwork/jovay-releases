# Jovay RPC 节点 v0.15.2 升级手册（Testnet）

[English](./jovay-rpc-node-upgrade.md) | 中文

本文仅适用于 **Jovay Testnet** 上从 v0.15.0 升级到 `0.15.2-rc1` 的 RPC 节点。节点必须已使用 `linux/amd64` 的 `l2-sequencer` 镜像，且未开启全量状态 KV 缓存（全缓存）。

> **禁止将 `l2-rpc` 直接替换为 `l2-sequencer`。** 已开启全缓存，或节点角色、镜像系列、缓存模式、数据布局中任一项未核实的节点，请保留原镜像，等待适用于该配置且验证通过的升级方案。不要为使用此镜像而关闭全缓存。

## Release Information

本候选版本修复了 WebSocket 日志重复推送问题，统一了订阅、交易回执和区块回执中的 `logIndex`，并改进交易池启动流程，限制高负载下在途 RPC 请求的数量和总大小。

| Item | Value |
| --- | --- |
| Network / Chain ID | Jovay Testnet · `2019775` (`0x1ed1bf`) |
| Product Version | v0.15.2 |
| Build Version | `0.15.2-rc1` |
| Image | `jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.2-rc1` |
| Digest | `sha256:11fa4d6ff4354882645ebf417f71869a9e1459a9d1d4d00f9f7848a7d0c47706` |
| OS / Architecture | `linux/amd64` |

## Verify the Public Image Digest

在拉取镜像或修改部署前，查询上表指定标签的外仓 manifest。

```bash
docker buildx imagetools inspect jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.2-rc1
```

逐字比对顶层 `Digest` 和表内完整摘要。**查询失败、摘要缺失或不一致时立即停止。** 本地镜像 ID、配置摘要或其他仓库的摘要均不能代替本次核验。

## Upgrade Impact

逐台升级 RPC 节点，确保其余节点能在单台停机期间承接流量。保留现有账本、创世配置、节点身份及 `data/`、`log/`、`conf/` 挂载。不要清空数据目录、替换快照或修改 `conf/VERSION`。

更换镜像不会改变链上协议排期。Spec 31 激活属于独立的网络操作。继续之前请先阅读[回滚限制](#rollback)。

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
| 镜像系列 | 核对运行中的镜像 ID 与已记录的仓库摘要的对应关系。仅限已运行 `linux/amd64` 版 `l2-sequencer` 的节点。 |
| 缓存模式 | `l2-rpc` 模板默认开启全缓存。核对当前和目标的实际生效配置，确认两者的 `mygrid_client_enable_full_state_kv_db` 均已关闭。无法确认生效值时停止。 |
| 数据布局 | 确认两套配置的账本路径和所有数据路径均指向相同的原有卷。逐一核对独立磁盘、读写权限和实际路径下的原始启动标记。 |

先检查当前容器内的启动标记，再按目标挂载和路径核实磁盘上的对应文件。缺失标记可能触发首次初始化。**缺失即停，禁止手动补造标记。**

```bash
docker exec jovay-rpc sh -ec 'test -f "${MYGRID_PLACEMENT_DIR:?}/${MYGRID_PROJECT_DATA_PATH:?}/.first_run_completed"'
```

记录原镜像摘要、配置、挂载、稳定高度和区块哈希。安全备份 Compose 文件及配置，准备覆盖全部数据卷的一致恢复点。按[升级后检查](#post-upgrade-checks)确认当前节点健康且高度持续增长。

## Upgrade Steps

### 1. Pull the pinned image and rehearse

仅在上述检查全部通过后，按 manifest 摘要拉取镜像。平台必须为 `linux/amd64`。记录本地镜像 ID，供启动后核对。

```bash
IMAGE='jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer@sha256:11fa4d6ff4354882645ebf417f71869a9e1459a9d1d4d00f9f7848a7d0c47706'
docker pull --platform linux/amd64 "$IMAGE"
docker image inspect --format '{{.Os}}/{{.Architecture}} {{.Id}}' "$IMAGE"
```

先在起始版本、缓存模式、磁盘布局均相同的隔离副本上演练以下步骤。副本不得接入业务流量或访问在线节点的卷。验证历史读取、追块、冷启动和恢复。**演练或恢复验证未完成时停止。**

### 2. Pin the RPC service image

在原 `docker-compose.yml` 或等效 Compose 配置文件中仅修改目标服务的 `image` 字段。以下片段仅展示修改位置，保留其余配置，包括所有挂载和优雅退出等待时间。

```yaml
services:
  rpc-node:
    image: jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer@sha256:11fa4d6ff4354882645ebf417f71869a9e1459a9d1d4d00f9f7848a7d0c47706
```

```bash
docker compose config --quiet
docker compose config --images rpc-node
```

核对解析后的 RPC 镜像引用与上面的固定摘要引用完全相同。将实际挂载和启动路径与原记录对照。若其他服务或配置发生变化，在摘流前停止。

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

使用节点的 HTTP 直连地址和独立可信的 Testnet 参考节点。在本地将 `PEER_RPC` 设为参考节点的 URL。在同一 Bash 会话中执行以下两段示例。第一段依次输出本机和参考节点的链 ID、最新高度和安全高度。报错或缺少结果时立即停止。

```bash
NODE_RPC='http://127.0.0.1:18100/'
jovay_check_rpc() {
  curl -fsS --max-time 10 -H 'Content-Type: application/json' --data "$2" "$1" |
    jq -ce 'if .error or .result == null then error("RPC check failed") else .result end'
}
(
  set -eo pipefail
  for endpoint in "$NODE_RPC" "${PEER_RPC:?Set the trusted Testnet peer URL}"; do
    jovay_check_rpc "$endpoint" '{"jsonrpc":"2.0","id":1,"method":"eth_chainId","params":[]}' |
      jq -er 'if . == "0x1ed1bf" then . else error("Wrong chain ID") end'
    jovay_check_rpc "$endpoint" '{"jsonrpc":"2.0","id":2,"method":"eth_blockNumber","params":[]}' |
      jq -er 'select(test("^0x[0-9a-fA-F]+$"))'
    jovay_check_rpc "$endpoint" '{"jsonrpc":"2.0","id":3,"method":"eth_getBlockByNumber","params":["safe",false]}' |
      jq -er '.number | select(test("^0x[0-9a-fA-F]+$"))'
  done
)
```

两端的链 ID 均须为 `0x1ed1bf`。重复查询，确认节点持续追块并追平。取两端 **safe** 高度中较低者，将带 `0x` 前缀的十六进制高度赋给 `HEIGHT`。在两端查询该固定高度。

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
2. 与参考节点比对历史余额和交易回执。重连 WebSocket 的 `logs` 订阅，检查是否重复推送。核对每条事件的 `logIndex` 与交易回执和区块回执一致，重复读取后再次验证。
3. 全部检查通过后逐步恢复流量。观察 RPC 错误、延迟、重启次数和同步状态，至少持续五分钟并覆盖一个完整服务周期，再处理下一台。

## Rollback

若启动失败、同步停滞、任一比对失败或 RPC 错误增多，暂停后续升级。将异常节点摘流，保留日志、数据、配置差异及最后一致的区块。

> **Spec 31 一经登记，即使尚未激活，也禁止回退到 v0.15.0。** 如登记交易仍在处理中或排期无法确认，保持节点隔离并联系 Jovay 团队。恢复版本必须同时兼容当前和已排期的协议规则。

- 若变更尚未生效，原进程仍健康且符合协议要求，恢复备份的 Compose 配置并核对运行镜像。
- 仅在协议允许且恢复演练通过时，停止新容器并确认进程退出，按记录的**原镜像摘要**恢复镜像及配套配置。只有能证明没有新写入，或已用旧版本在新数据副本上通过读写、冷启动、追块和同高比对，才可复用原卷。
- 如果数据兼容性不明确，保留原盘。在隔离环境的独立卷上恢复已验证的恢复点并重新同步，或使用兼容版本向前修复。禁止清空账本或让另一个进程同时使用原卷。

恢复后重新完成全部[升级后检查](#post-upgrade-checks)，通过后再恢复流量。

## Troubleshooting

| 现象 | 处理方法 |
| --- | --- |
| 无法查询 manifest 或摘要不一致 | 核对仓库访问权限和完整标签。摘要核实前保留原镜像。 |
| 意外初始化或循环重启 | 停止异常节点。对照备份核查启动标记、磁盘挂载、文件属主及生成配置。 |
| 高度停滞或同高区块根不一致 | 保持摘流。结合最后一致区块核查 `log/profile.log` 和 `log/aldaba.log`，检查对等节点连通性，并按上文回滚条件处理。 |
