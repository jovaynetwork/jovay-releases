# Jovay RPC Node v0.14.0 Upgrade Manual

This document describes how to upgrade a Jovay RPC node from v0.13.x to v0.14.0.

This RPC node upgrade mainly requires replacing the `l2-rpc` container image and recreating the container. The RPC-related change in v0.14.0 is Sequencer State Derivation support, which enables Jovay ledger recovery from public L1 data. Standard RPC nodes do not need to enable `state_derivation_mode` or add State Derivation configuration for this upgrade.

## Release Information

| Product Version | Build Version | Docker Image | Description |
| --- | --- | --- | --- |
| v0.14.0 | 0.14.0-rc1 | `jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.14.0-rc1` | Support Sequencer State Derivation, enabling ledger recovery from L1 public data. Standard RPC nodes only need an image upgrade and do not need to enable `state_derivation_mode`. |

> If the official release announcement specifies a different `Build Version`, use the version from the release announcement and replace `${Build_Version}` accordingly in the commands below.

## Docker Image Details

To pull the image, use the following command:

```bash
docker pull jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.14.0-rc1
```

| Item | Value |
| --- | --- |
| Image | `jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.14.0-rc1` |
| Digest | `sha256:63514a9fb8ea8181a168107240ad9aff97e5c2c2b738bdf1d7fa76b32b302bf7` |
| OS / Architecture | `linux/amd64` |

You can verify the image digest before upgrading:

```bash
docker buildx imagetools inspect \
  jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.14.0-rc1
```

## Upgrade Impact

- RPC service will be temporarily unavailable during the upgrade. In production, remove the RPC node from the load balancer or upstream traffic entry before upgrading, and upgrade nodes one by one.
- This upgrade does not require downloading or replacing a snapshot, and it does not require clearing the `data/` directory.
- This upgrade does not require updating `conf/VERSION`. Since v0.11.0, spec version changes have been managed through the system contract. If a future release announcement provides different instructions, follow the release announcement.
- This upgrade does not require changing existing `conf/` files. Keep the current deployment directory's `data/`, `log/`, and `conf/` volume mounts.

## Prerequisites

Before upgrading, confirm that:

1. The current RPC node is healthy and the block height is increasing.
2. The host can pull the `l2-rpc` image from the Jovay release registry.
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
export Build_Version=0.14.0-rc1
export Docker_Image=jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:${Build_Version}
```

If the release announcement specifies a different `Build Version`, replace it with the announced version.

### 2. Pull the new image

```bash
docker pull ${Docker_Image}
```

### 3. Update docker-compose.yml

Update the `image` of the `rpc-node` service in `docker-compose.yml` to the v0.14.0 image:

```yaml
services:
  rpc-node:
    image: jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.14.0-rc1
```

On Linux, you can also replace the image tag with the following command:

```bash
cd $DEPLOY_DIR
sed -i 's#\(jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc\):[^[:space:]]*#\1:'"${Build_Version}"'#g' docker-compose.yml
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

If the node cannot start or cannot catch up after the upgrade, roll back to the previously recorded image version first. The following example rolls back to v0.13.0:

```bash
export Build_Version=0.13.0-rc1

cd $DEPLOY_DIR
sed -i 's#\(jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc\):[^[:space:]]*#\1:'"${Build_Version}"'#g' docker-compose.yml
docker-compose up -d
```

After rollback, continue observing node status through `docker logs -f jovay-rpc`, `log/profile.log`, and `eth_blockNumber`.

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
