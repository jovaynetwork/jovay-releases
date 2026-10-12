# Jovay RPC 节点 v0.15.1 升级手册

本文档用于指导 Jovay RPC 节点从 v0.15.0 升级到 v0.15.1。

本次升级方式不变：替换节点容器镜像并重建容器，同时保留现有数据和配置挂载。
v0.15.1 加强 typed transaction 签名合法性校验，确保 Batch 序列化能够无损保留
历史异常 `yParity`，避免超大 MODEXP 输入触发异常内存分配，并扩展基于
execution-specs 的 EIP 兼容性测试覆盖；同时在 Spec 31 下新增 Osaka MODEXP
规则，包括 EIP-7823 和 EIP-7883。

## Release Information

| Product Version | Build Version | Docker Image | Description |
| --- | --- | --- | --- |
| v0.15.1 | 0.15.1-rc1 | `jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.1-rc1` | EVM 兼容性和稳定性维护版本；现有 RPC 节点的数据与配置可继续保留。 |

> 如果正式 release 公告中指定了不同的 `Build Version`，请以 release 公告为准，并同步替换下文中的 `${Build_Version}`。

> v0.15.1 的公开节点产物发布在 `l2-sequencer` 镜像仓库中；现有 RPC 节点的部署角色、服务名称、数据目录结构和升级方式均保持不变。

## Docker Image Details

本次升级请使用以下镜像：

```bash
docker pull jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.1-rc1
```

| Item | Value |
| --- | --- |
| Image | `jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.1-rc1` |
| Digest | `sha256:6f7e35a852914116ad117efe5d41fb88472f2c9573fe2e28576f1d8a023ae21b` |
| OS / Architecture | `linux/amd64` |

升级前可以使用以下命令确认镜像元信息：

```bash
docker buildx imagetools inspect \
  jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.1-rc1
```

## Upgrade Impact

- 升级期间 RPC 服务会短暂不可用。生产环境建议先将待升级 RPC 节点从负载均衡或上游流量入口摘流，再逐台滚动升级。
- 本次升级不需要重新下载或替换 snapshot，不需要清空 `data/` 目录。
- 本次升级不需要更新 `conf/VERSION`。自 0.11.0 之后，spec version 变更通过系统合约管理；如后续 release 公告另有说明，以公告为准。
- 本次升级不要求修改现有 `conf/` 配置。请保留当前部署目录下的 `data/`、`log/`、`conf/` 挂载方式。
- 镜像升级本身不会修改链上的 spec version 排期，也不需要执行数据库迁移或合约迁移。
- Spec 31 激活是独立的网络运营操作。激活前必须确认外部 RPC、内部 RPC、主备
  Sequencer、Tracer，以及依赖区块或 Trace 数据的 Relayer 和监控链路均已运行兼容
  Spec 31 的版本；协议激活不属于本 RPC 节点升级手册的操作范围。

## Prerequisites

升级前确认：

1. 当前 RPC 节点运行正常，区块高度持续增长。
2. 宿主机可以拉取 Jovay release registry 中的 `l2-sequencer` 镜像。
3. 已确认当前部署目录，例如：

```bash
export DEPLOY_DIR=/path/to/jovay-rpc
```

4. 已记录当前镜像版本，便于异常时回滚：

```bash
cd $DEPLOY_DIR
docker inspect --format '{{.Config.Image}}' jovay-rpc
```

5. 备份当前 `docker-compose.yml`：

```bash
cd $DEPLOY_DIR
cp docker-compose.yml docker-compose.yml.bak.$(date +%Y%m%d%H%M%S)
```

> 如果环境使用 Docker Compose v2，可将下文中的 `docker-compose` 替换为 `docker compose`。

## Upgrade Steps

### 1. Set the target image

```bash
export Build_Version=0.15.1-rc1
export Docker_Image=jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:${Build_Version}
```

如 release 公告指定了不同的 `Build_Version`，请替换为公告中的版本号。

### 2. Pull the new image

```bash
docker pull ${Docker_Image}
```

### 3. Update docker-compose.yml

将 `docker-compose.yml` 中 `rpc-node` 服务的 `image` 修改为 v0.15.1 镜像：

```yaml
services:
  rpc-node:
    image: jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.1-rc1
```

也可以在 Linux 环境中使用以下命令替换镜像 tag：

```bash
cd $DEPLOY_DIR
sed -i -E "s#jovay-release-registry\\.cn-hongkong\\.cr\\.aliyuncs\\.com/jovay/l2-(rpc|sequencer):[^[:space:]]*#${Docker_Image}#g" docker-compose.yml
```

### 4. Recreate the container

```bash
cd $DEPLOY_DIR
docker-compose up -d
```

`docker-compose up -d` 会根据新的 image 配置重建 `jovay-rpc` 容器，并保留现有 volume 挂载的数据和配置。

### 5. Check startup logs

```bash
docker logs -f jovay-rpc
```

看到以下日志时，说明 RPC 节点进程已启动成功：

```plain
App Initialize succeed
```

随后观察 `profile.log`，确认稳定块高度持续增长：

```bash
tail -f $DEPLOY_DIR/log/profile.log | grep "Tag: UpdateStableBlock"
```

日志中应持续出现递增的 `BLOCKNUMBER` 或 `SEQNUMBER`。

### 6. Verify JSON-RPC

查询当前区块高度：

```bash
curl 127.0.0.1:18100/ \
  -X POST \
  -H "Content-Type: application/json" \
  --data '{"method":"eth_blockNumber","params":[],"id":1,"jsonrpc":"2.0"}'
```

间隔一段时间重复查询，确认返回高度持续增长。

## Post-upgrade Checks

升级完成后建议检查：

1. 容器使用的镜像已切换到目标版本：

```bash
docker inspect --format '{{.Config.Image}}' jovay-rpc
```

2. 容器状态正常：

```bash
docker ps --filter name=jovay-rpc
```

3. 关键日志没有持续新增的异常：

```bash
grep -iE "error|fail|fatal" $DEPLOY_DIR/log/aldaba.log | tail -50
```

4. RPC 区块高度持续追块，且上游负载均衡或业务调用恢复正常。

## Rollback

如果升级后节点无法正常启动或无法追块，请先确认 Spec 31 是否已经激活。在激活前，
或者由 Jovay 团队协调实施网络级回滚时，可以回退到升级前记录的镜像版本，并保留
日志用于排查。以下示例回退到 v0.15.0 RPC 镜像：

```bash
export Previous_Docker_Image=jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.15.0-rc1

cd $DEPLOY_DIR
sed -i -E "s#jovay-release-registry\\.cn-hongkong\\.cr\\.aliyuncs\\.com/jovay/l2-(rpc|sequencer):[^[:space:]]*#${Previous_Docker_Image}#g" docker-compose.yml
docker-compose up -d
```

回滚后继续通过 `docker logs -f jovay-rpc`、`log/profile.log` 和 `eth_blockNumber` 观察节点状态。

> Spec 31 激活后，不要自行回退到 v0.15.0 或更早的镜像，这些版本不具备
> Spec 31 所需的 MODEXP 处理规则。请联系 Jovay 团队，使用与当前网络兼容的镜像，
> 或者执行经过协调的网络级回滚方案。

除非 release 公告或 Jovay 团队明确要求，不要在本次升级或回滚过程中删除 `data/public`、`data/history_kvdbs` 等链数据目录。

## Troubleshooting

### Image pull failed

检查宿主机网络、镜像仓库访问权限以及 `Docker_Image` 是否与 release 公告一致。

### Container repeatedly restarts

查看容器标准输出和 `aldaba.log`：

```bash
docker logs --tail 200 jovay-rpc
tail -200 $DEPLOY_DIR/log/aldaba.log
```

重点确认配置文件挂载路径是否仍然正确，以及 `conf/` 中现有配置是否被误覆盖。

### Block height does not increase

先确认容器已启动成功，再检查：

1. `log/profile.log` 是否持续输出 `Tag: UpdateStableBlock`。
2. 当前节点是否能访问 Jovay 网络的 HTTP/P2P endpoint。
3. `eth_blockNumber` 是否可正常返回。

如果高度长时间不增长，建议先摘流该节点，保留日志后再回滚镜像。
