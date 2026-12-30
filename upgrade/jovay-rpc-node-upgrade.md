# Jovay RPC Node v0.15.1 Upgrade Manual

English | [中文](./jovay-rpc-node-upgrade-cn.md)

This guide covers the upgrade from v0.15.0 to `0.15.1-rc1` for standard external RPC nodes running `l2-rpc` on `linux/amd64`. Keep the same image repository and upgrade only the RPC service.

> **Keep full-state KV caching enabled.** This is an in-place upgrade of an existing `l2-rpc` node. If the image family differs, full caching is off, or the role, effective cache mode, or disk layout is uncertain, stop and retain the current deployment. Do not switch image families or toggle caching on an existing ledger.

## Release Information

This release validates typed-transaction `yParity`, signature scalars, and the EIP-2 low-`s` rule. It rejects invalid signatures and skips invalid persisted transactions during recovery. The Relayer preserves historical `yParity` values during Batch encoding. MODEXP handles oversized inputs safely and applies the Osaka rules in EIP-7823 and EIP-7883 under Spec 31. Execution tests cover L2 receipts, L1 Batch commits, and TEE verification.

| Item | Value |
| --- | --- |
| Scope | Standard external RPC nodes |
| Product Version | v0.15.1 |
| Build Version | `0.15.1-rc1` |
| Image | `jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.15.1-rc1` |
| Digest | `sha256:428a7ec1ab132f98e7352d34d30cf742d3d3e4cb38cfdb53392d8f68e27bb628` |
| OS / Architecture | `linux/amd64` |

## Verify the Public Image Digest

Read the manifest for the exact tag above before pulling the image or changing the deployment.

```bash
docker buildx imagetools inspect jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc:0.15.1-rc1
```

Compare the top-level `Digest` with the full value in the table. **Stop if the lookup fails or the digest is missing or different.** A local image ID, a configuration digest, or a digest from another registry cannot serve as this check.

## Upgrade Impact

Upgrade one RPC node at a time. Make sure the remaining nodes can handle the traffic while the selected node is offline. Keep the existing ledger, genesis, node identity, and `data/`, `log/`, and `conf/` mounts. Do not clear the data directory, replace the snapshot, or edit `conf/VERSION`.

Standard RPC nodes need no local database or contract migration. Leave State Derivation and L1 message settings unchanged. The upgrade leaves the on-chain protocol schedule unchanged. Spec 31 activation is a separate network operation. Review the [rollback limits](#rollback) before proceeding.

## Prerequisites

Run the examples in the original deployment directory using Bash, Docker Compose v2, `curl`, and `jq`. They assume one container named `jovay-rpc` for the `rpc-node` service. Substitute your actual names. Keep the same Compose project, file order, and environment options throughout. Stop on any command failure or unexplained difference.

```bash
docker compose ps rpc-node
docker inspect --format '{{.Config.Image}} {{.Image}} {{.State.Status}}' jovay-rpc
docker image inspect --format '{{json .RepoDigests}}' "$(docker inspect --format '{{.Image}}' jovay-rpc)"
docker inspect --format '{{range .Mounts}}{{println .Source .Destination .RW}}{{end}}' jovay-rpc
```

| Check | Requirement |
| --- | --- |
| Node role | Confirm the node serves RPC requests only. Use separate procedures for block production, standby sequencing, or state derivation. A service name does not establish a role or cache mode. |
| Image family | Match the current image ID to its recorded repository digest. Continue only for a verified `l2-rpc` deployment on `linux/amd64`. |
| Cache mode | The `l2-rpc` template sets `mygrid_client_enable_full_state_kv_db` to `true`. Mounted files can override image defaults. Check the effective value on the current node and the proposed deployment. Both must be `true`. |
| Data layout | Map the ledger and every data path to the same backing volumes in both configurations. Check separate disks, permissions, and the original startup marker at the resolved path. |

Compare the actual volume sources and destinations with the proposed Compose settings. The standard deployment uses the following mounts. Keep any existing overrides and separate disks, including the full-state KV database. If any path resolves to an empty or different volume, stop.

| Existing host path | Standard container path |
| --- | --- |
| `data/` | `/opt/l2_deploy/light/data` |
| `log/` | `/opt/l2_deploy/light/log` |
| `conf/` | `/opt/l2_deploy/conf` |
| `conf/VERSION` | `/opt/l2_deploy/bin/VERSION` |

Check the mounted input and the generated runtime configuration. The example uses the standard paths. For a custom layout, identify the files the process actually reads. Repeat these checks in rehearsal and after recreation. A missing `.first_run_completed` marker may trigger a new ledger. **Stop if the original marker is missing at the resolved path. Never create it manually.**

```bash
docker exec jovay-rpc jq -e '.config.mygrid.expert_flags.mygrid_client_enable_full_state_kv_db == true' /opt/l2_deploy/conf/mygrid.conf.json
docker exec jovay-rpc jq -e '.config.mygrid.expert_flags.mygrid_client_enable_full_state_kv_db == true' /opt/l2_deploy/light/conf/mygrid.conf.json
docker exec jovay-rpc sh -ec 'test -f "${MYGRID_PLACEMENT_DIR:?}/${MYGRID_PROJECT_DATA_PATH:?}/.first_run_completed"'
```

Record the current digest, configuration, mounts, stable height, and block hash. Back up the Compose files and configuration securely. Prepare a consistent recovery point across all data volumes. Confirm the node is healthy and advancing using the [RPC checks](#post-upgrade-checks).

## Upgrade Steps

### 1. Pull the pinned image and rehearse

Only after the checks above pass, pull by manifest digest. The platform must be `linux/amd64`. Record the local image ID for the startup check.

```bash
IMAGE='jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc@sha256:428a7ec1ab132f98e7352d34d30cf742d3d3e4cb38cfdb53392d8f68e27bb628'
docker pull --platform linux/amd64 "$IMAGE"
docker image inspect --format '{{.Os}}/{{.Architecture}} {{.Id}}' "$IMAGE"
```

First rehearse the following steps on an isolated copy with the same starting build, cache mode, and disk layout. Keep it out of the traffic pool and give it no access to the live volumes. Verify historical reads, catch-up, a cold restart, and recovery. **Stop if the rehearsal or recovery is incomplete.**

### 2. Pin the RPC service image

In your existing `docker-compose.yml` or equivalent Compose file, change only the `image` field for the selected service. This excerpt shows the field to edit. Preserve the rest of the file, including all mounts and the shutdown grace period.

```yaml
services:
  rpc-node:
    image: jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-rpc@sha256:428a7ec1ab132f98e7352d34d30cf742d3d3e4cb38cfdb53392d8f68e27bb628
```

```bash
docker compose config --quiet
docker compose config --images rpc-node
```

The resolved RPC image must match the pinned reference exactly. Check that the host paths, mount targets, permissions, and startup paths match your records. Stop before draining the node if any other setting or service changes.

### 3. Drain and stop one node

Remove the node from traffic, wait for outstanding requests to finish, and record the last stable block. Use the graceful shutdown tested in rehearsal.

```bash
docker compose stop rpc-node
docker inspect --format '{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}' jovay-rpc
```

Confirm that the container has exited cleanly with the status observed in rehearsal (for example, `exited 0 false`) and the old process has released the database. Stop on a timeout, forced exit, or uncertain ownership. Never run two processes against the same database.

### 4. Recreate only the RPC service

Recheck the disks and startup marker before starting the replacement. Keep traffic off the node.

```bash
docker compose up -d --no-deps --no-build --pull never rpc-node
docker compose ps rpc-node
docker inspect --format '{{.Config.Image}} {{.Image}} {{.RestartCount}}' jovay-rpc
docker logs --tail 100 jovay-rpc
```

Match the running reference and image ID to step 1. Recheck the generated configuration, cache mode, mounts, and node identity. Check for `App Initialize succeed` and advancing `Tag: UpdateStableBlock` entries in `log/profile.log`. If the node initializes a fresh ledger, restarts repeatedly, or reports storage errors, stop it and keep it isolated.

## Post-upgrade Checks

Use the direct HTTP endpoint and a trusted, independent peer on the same network. Set `PEER_RPC` to that peer's URL. Set `EXPECTED_CHAIN_ID` from your network configuration in hex (for example, `0x1ed1bf` on Jovay Testnet). Run both examples in one Bash session. The first prints the chain ID, latest height, and safe height for each endpoint, starting with the local node. Stop on errors or missing results.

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

Both chain IDs must match `EXPECTED_CHAIN_ID`. Repeat the queries to confirm catch-up. Set `HEIGHT` to the lower of the two **safe** heights in hexadecimal, including `0x`. Query that exact height on both endpoints.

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

1. Expect one matching block with the requested `number` and all five hashes and roots. Repeat at the last stable block recorded before shutdown and a new stable block after restart. A rising height alone is insufficient.
2. Compare historical balances, typed-transaction fields (including `yParity`), and transaction receipts with the peer. Confirm WebSocket subscriptions reconnect and the node continues to serve requests.
3. Restore traffic gradually only after all checks pass. Monitor RPC errors, latency, restart count, and synchronization for at least five minutes and one normal service cycle before moving to the next node.

## Rollback

If startup fails, synchronization stalls, any comparison fails, or RPC errors increase, stop the rollout. Remove the affected node from traffic and preserve the logs, data, configuration differences, and last matching block.

> **Once Spec 31 is scheduled, even before activation, do not roll back to v0.15.0 or earlier.** If scheduling is pending or uncertain, keep the node isolated and check with the Jovay team. Use a build compatible with both current and scheduled protocol rules.

- If the original process is healthy, compatible with the protocol, and still running the original image, restore the saved Compose configuration and verify the running image.
- Only if the protocol allows it and recovery was rehearsed, stop the replacement, verify it has exited, and restore the recorded image **by digest** and the matching configuration. Reuse the volumes only if no new writes occurred or the old build was tested on a copy of the new data through reads, writes, cold restart, catch-up, and block comparison.
- If data compatibility is uncertain, preserve the original disks. Restore a verified recovery point on separate volumes in isolation and resynchronize, or move forward with a compatible build. Never clear the ledger or start a second process on the same volumes.

For a permitted rollback, restore the recorded `l2-rpc` image by its original repository digest and restore the matching settings for `rpc-node`. Verify the resolved digest and mounts, then follow the single-service start and [post-upgrade checks](#post-upgrade-checks) before restoring traffic.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| Manifest unavailable or digest mismatch | Check registry access and the exact tag. Keep the current image until the digest is verified. |
| Unexpected initialization or restart loop | Stop the affected node. Check the startup marker, mounted disks, file ownership, and generated configuration against the backup. |
| Height stalls or roots differ | Keep traffic off the node. Compare `log/profile.log` and `log/aldaba.log` with the last matching block, check peer connectivity, and apply the rollback rules above. |
