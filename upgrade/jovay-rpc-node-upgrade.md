# Jovay RPC Node v0.15.2 Upgrade Manual (Testnet)

English | [中文](./jovay-rpc-node-upgrade-cn.md)

This guide covers the move from v0.15.0 to `0.15.2-rc1` on **Jovay Testnet only**. It applies to RPC nodes already running `l2-sequencer` on `linux/amd64` with full-state KV caching disabled.

> **Do not replace `l2-rpc` with `l2-sequencer`.** Keep the current image if full caching is enabled or if the node role, image family, cache mode, or data layout is unverified. Wait for a validated upgrade path for that configuration. Do not disable full caching to use this image.

## Release Information

The release candidate fixes duplicate WebSocket log notifications and keeps `logIndex` consistent across subscriptions, transaction receipts, and block receipts. It also improves transaction pool startup and limits the number and total size of outstanding RPC requests under load.

| Item | Value |
| --- | --- |
| Network / Chain ID | Jovay Testnet · `2019775` (`0x1ed1bf`) |
| Product Version | v0.15.2 |
| Build Version | `0.15.2-rc1` |
| Image | `jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.2-rc1` |
| Digest | `sha256:11fa4d6ff4354882645ebf417f71869a9e1459a9d1d4d00f9f7848a7d0c47706` |
| OS / Architecture | `linux/amd64` |

## Verify the Public Image Digest

Read the manifest for the exact tag above before pulling the image or changing the deployment.

```bash
docker buildx imagetools inspect jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer:0.15.2-rc1
```

Compare the top-level `Digest` with the full value in the table. **Stop if the lookup fails or the digest is missing or different.** A local image ID, a configuration digest, or a digest from another registry cannot serve as this check.

## Upgrade Impact

Upgrade one RPC node at a time. Make sure the remaining nodes can handle the traffic while the selected node is offline. Keep the existing ledger, genesis, node identity, and `data/`, `log/`, and `conf/` mounts. Do not clear the data directory, replace the snapshot, or edit `conf/VERSION`.

The image change leaves the on-chain protocol schedule intact. Spec 31 activation is a separate network operation. Review the [rollback limits](#rollback) before proceeding.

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
| Image family | Match the running image ID to its recorded repository digest. Proceed only for an existing `l2-sequencer` deployment on `linux/amd64`. |
| Cache mode | The `l2-rpc` template enables full caching by default. Verify that `mygrid_client_enable_full_state_kv_db` is disabled in both the current and proposed effective configurations. If you cannot establish the effective value, stop. |
| Data layout | Map the ledger and every data path to the same backing volumes in both configurations. Check separate disks, permissions, and the original startup marker at the resolved path. |

Check the marker inside the current container. Also check the corresponding location on disk using the proposed mounts and paths. A missing marker can trigger a fresh initialization. **Stop if it is missing. Never create it manually.**

```bash
docker exec jovay-rpc sh -ec 'test -f "${MYGRID_PLACEMENT_DIR:?}/${MYGRID_PROJECT_DATA_PATH:?}/.first_run_completed"'
```

Record the current digest, configuration, mounts, stable height, and block hash. Back up the Compose files and configuration securely. Prepare a consistent recovery point across all data volumes. Confirm the node is healthy and advancing using the [RPC checks](#post-upgrade-checks).

## Upgrade Steps

### 1. Pull the pinned image and rehearse

Only after the checks above pass, pull by manifest digest. The platform must be `linux/amd64`. Record the local image ID for the startup check.

```bash
IMAGE='jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer@sha256:11fa4d6ff4354882645ebf417f71869a9e1459a9d1d4d00f9f7848a7d0c47706'
docker pull --platform linux/amd64 "$IMAGE"
docker image inspect --format '{{.Os}}/{{.Architecture}} {{.Id}}' "$IMAGE"
```

First rehearse the following steps on an isolated copy with the same starting build, cache mode, and disk layout. Keep it out of the traffic pool and give it no access to the live volumes. Verify historical reads, catch-up, a cold restart, and recovery. **Stop if the rehearsal or recovery is incomplete.**

### 2. Pin the RPC service image

In your existing `docker-compose.yml` or equivalent Compose file, change only the `image` field for the selected service. This excerpt shows the field to edit. Preserve the rest of the file, including all mounts and the shutdown grace period.

```yaml
services:
  rpc-node:
    image: jovay-release-registry.cn-hongkong.cr.aliyuncs.com/jovay/l2-sequencer@sha256:11fa4d6ff4354882645ebf417f71869a9e1459a9d1d4d00f9f7848a7d0c47706
```

```bash
docker compose config --quiet
docker compose config --images rpc-node
```

Check that the resolved RPC image matches the pinned reference exactly. Compare the resolved mounts and startup paths with the recorded values. If any other service or setting changes, stop before taking the node offline.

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

Use the node's direct HTTP endpoint and an independent, trusted Testnet peer. Set `PEER_RPC` locally to that peer's URL. Run both examples in the same Bash session. For each endpoint, the first check prints the chain ID, latest height, and safe height, starting with the local node. Stop on errors or missing results.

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

Both chain IDs must be `0x1ed1bf`. Repeat the queries to confirm that the node catches up. Set `HEIGHT` to the lower of the two **safe** heights as a hexadecimal quantity, including `0x`. Query that exact height on both endpoints.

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
2. Compare historical balances and transaction receipts with the peer. Reconnect a WebSocket `logs` subscription and check for duplicate events. Compare each event's `logIndex` with the transaction and block receipts, including after a repeated read.
3. Restore traffic gradually only after all checks pass. Monitor RPC errors, latency, restart count, and synchronization for at least five minutes and one normal service cycle before moving to the next node.

## Rollback

If startup fails, synchronization stalls, any comparison fails, or RPC errors increase, stop the rollout. Remove the affected node from traffic and preserve the logs, data, configuration differences, and last matching block.

> **Once Spec 31 is scheduled, even before activation, do not roll back to v0.15.0.** If scheduling is pending or uncertain, keep the node isolated and check with the Jovay team. Use a compatible build for the current and scheduled protocol rules.

- If the original process is healthy, compatible with the protocol, and still running the original image, restore the saved Compose configuration and verify the running image.
- Only if the protocol allows it and recovery was rehearsed, stop the replacement, verify it has exited, and restore the recorded image **by digest** and the matching configuration. Reuse the volumes only if no new writes occurred or the old build was tested on a copy of the new data through reads, writes, cold restart, catch-up, and block comparison.
- If data compatibility is uncertain, preserve the original disks. Restore a verified recovery point on separate volumes in isolation and resynchronize, or move forward with a compatible build. Never clear the ledger or start a second process on the same volumes.

Repeat all [post-upgrade checks](#post-upgrade-checks) before returning a recovered node to service.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| Manifest unavailable or digest mismatch | Check registry access and the exact tag. Keep the current image until the digest is verified. |
| Unexpected initialization or restart loop | Stop the affected node. Check the startup marker, mounted disks, file ownership, and generated configuration against the backup. |
| Height stalls or roots differ | Keep traffic off the node. Compare `log/profile.log` and `log/aldaba.log` with the last matching block, check peer connectivity, and apply the rollback rules above. |
