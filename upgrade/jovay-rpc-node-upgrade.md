# Jovay RPC Node v0.15.1 Upgrade Manual

This document describes how to upgrade a Jovay RPC node from v0.15.0 to v0.15.1.

The upgrade procedure is unchanged: replace the node container image and
recreate the container while preserving the existing data and configuration
mounts. v0.15.1 hardens typed-transaction signature validation, preserves
historical abnormal `yParity` values during Batch serialization, prevents
oversized MODEXP inputs from causing excessive memory allocation, adds Osaka
MODEXP behavior for EIP-7823 and EIP-7883 behind Spec 31, and expands
execution-specs conformance coverage.

## Release Information

| Product Version | Build Version | Docker Image | Description |
| --- | --- | --- | --- |
| v0.15.1 | 0.15.1-rc1 | `jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.1-rc1` | EVM compatibility and robustness maintenance release. Existing RPC node data and configuration can be preserved. |

> If the official release announcement specifies a different `Build Version`, use the version from the release announcement and replace `${Build_Version}` accordingly in the commands below.

> The v0.15.1 public node artifact is published in the `l2-sequencer` image repository. The deployment role, service name, data layout, and upgrade procedure for an existing RPC node remain unchanged.

## Docker Image Details

To pull the image, use the following command:

```bash
docker pull jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.1-rc1
```

| Item | Value |
| --- | --- |
| Image | `jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.1-rc1` |
| Digest | `sha256:6f7e35a852914116ad117efe5d41fb88472f2c9573fe2e28576f1d8a023ae21b` |
| OS / Architecture | `linux/amd64` |

You can verify the image digest before upgrading:

```bash
docker buildx imagetools inspect \
  jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.1-rc1
```

## Upgrade Impact

- RPC service will be temporarily unavailable during the upgrade. In production, remove the RPC node from the load balancer or upstream traffic entry before upgrading, and upgrade nodes one by one.
- This upgrade does not require downloading or replacing a snapshot, and it does not require clearing the `data/` directory.
- This upgrade does not require updating `conf/VERSION`. Since v0.11.0, spec version changes have been managed through the system contract. If a future release announcement provides different instructions, follow the release announcement.
- This upgrade does not require changing existing `conf/` files. Keep the current deployment directory's `data/`, `log/`, and `conf/` volume mounts.
- The image upgrade does not itself modify the on-chain spec-version schedule,
  and it does not require a database or contract migration.
- Spec 31 activation is a separate network-operator action. Before activation,
  the operator must confirm that external RPC nodes, internal RPC nodes, active
  and standby Sequencers, Tracers, and dependent Relayer or monitoring paths all
  run compatible binaries. Protocol activation is not part of this RPC node
  procedure.

## Prerequisites

Before upgrading, confirm that:

1. The current RPC node is healthy and the block height is increasing.
2. The host can pull the `l2-sequencer` image from the Jovay release registry.
3. The current deployment directory is known, for example:

```bash
export DEPLOY_DIR=/path/to/jovay-rpc
```

4. The current image version has been recorded for rollback:

```bash
cd $DEPLOY_DIR
docker inspect --format '{{.Config.Image}}' jovay-rpc
```

5. The current `docker-compose.yml` has been backed up:

```bash
cd $DEPLOY_DIR
cp docker-compose.yml docker-compose.yml.bak.$(date +%Y%m%d%H%M%S)
```

> If the environment uses Docker Compose v2, replace `docker-compose` with `docker compose` in the commands below.

## Upgrade Steps

### 1. Set the target image

```bash
export Build_Version=0.15.1-rc1
export Docker_Image=jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:${Build_Version}
```

If the release announcement specifies a different `Build Version`, replace it with the announced version.

### 2. Pull the new image

```bash
docker pull ${Docker_Image}
```

### 3. Update docker-compose.yml

Update the `image` of the `rpc-node` service in `docker-compose.yml` to the v0.15.1 image:

```yaml
services:
  rpc-node:
    image: jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.1-rc1
```

On Linux, you can also replace the image tag with the following command:

```bash
cd $DEPLOY_DIR
sed -i -E "s#jovay-release-registry\\.cn-hongkong\\.cr\\.aliyuncs\\.com/jovay/l2-(rpc|sequencer):[^[:space:]]*#${Docker_Image}#g" docker-compose.yml
```

### 4. Recreate the container

```bash
cd $DEPLOY_DIR
docker-compose up -d
```

`docker-compose up -d` recreates the `jovay-rpc` container according to the new image configuration while preserving existing data and configuration volume mounts.

### 5. Check startup logs

```bash
docker logs -f jovay-rpc
```

The RPC node process has started successfully when the following log appears:

```plain
App Initialize succeed
```

Then watch `profile.log` and confirm that the stable block height keeps increasing:

```bash
tail -f $DEPLOY_DIR/log/profile.log | grep "Tag: UpdateStableBlock"
```

The log should continue to show increasing `BLOCKNUMBER` or `SEQNUMBER` values.

### 6. Verify JSON-RPC

Query the current block height:

```bash
curl 127.0.0.1:18100/ \
  -X POST \
  -H "Content-Type: application/json" \
  --data '{"method":"eth_blockNumber","params":[],"id":1,"jsonrpc":"2.0"}'
```

Repeat the query after a short interval and confirm that the returned height keeps increasing.

## Post-upgrade Checks

After the upgrade, check that:

1. The container is using the target image:

```bash
docker inspect --format '{{.Config.Image}}' jovay-rpc
```

2. The container status is normal:

```bash
docker ps --filter name=jovay-rpc
```

3. Key logs do not show continuously increasing errors:

```bash
grep -iE "error|fail|fatal" $DEPLOY_DIR/log/aldaba.log | tail -50
```

4. The RPC block height keeps catching up and upstream load balancer or business traffic has recovered.

## Rollback

If the node cannot start or cannot catch up after the upgrade, first confirm
whether Spec 31 has already been activated. Before activation, or as part of a
rollback coordinated with the Jovay team, roll back to the previously recorded
image and preserve the logs for troubleshooting. The following example rolls
back to the v0.15.0 RPC image:

```bash
export Previous_Docker_Image=jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.15.0-rc1

cd $DEPLOY_DIR
sed -i -E "s#jovay-release-registry\\.cn-hongkong\\.cr\\.aliyuncs\\.com/jovay/l2-(rpc|sequencer):[^[:space:]]*#${Previous_Docker_Image}#g" docker-compose.yml
docker-compose up -d
```

After rollback, continue observing node status through `docker logs -f jovay-rpc`, `log/profile.log`, and `eth_blockNumber`.

> Do not independently roll back to v0.15.0 or an earlier image after Spec 31
> has been activated. Those binaries do not implement the Spec 31 MODEXP rules.
> Contact the Jovay team and use a network-compatible image or a coordinated
> network rollback procedure.

Unless the release announcement or the Jovay team explicitly requires it, do not delete chain data directories such as `data/public` or `data/history_kvdbs` during this upgrade or rollback.

## Troubleshooting

### Image pull failed

Check the host network, image registry access permissions, and whether `Docker_Image` matches the release announcement.

### Container repeatedly restarts

Check the container stdout and `aldaba.log`:

```bash
docker logs --tail 200 jovay-rpc
tail -200 $DEPLOY_DIR/log/aldaba.log
```

Focus on whether configuration file mount paths are still correct and whether existing files under `conf/` were accidentally overwritten.

### Block height does not increase

Confirm that the container has started successfully, then check:

1. Whether `log/profile.log` continuously outputs `Tag: UpdateStableBlock`.
2. Whether the current node can access the Jovay Network HTTP/P2P endpoints.
3. Whether `eth_blockNumber` returns normally.

If the height does not increase for a long time, remove the node from traffic first, preserve logs, and then roll back the image.
