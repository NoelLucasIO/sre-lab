# ADR 0007: The app on k3s, with automatic rollback

**Status:** Accepted, 2026-11-06

**Retired 2026-11-23:** the app is no longer run; the pipeline, manifests and deployer this ADR describes were removed from the repo (see git history). Kept as a record.

## Context

Phase 2 needs an application pipeline that can undo a bad release with no one at the keyboard. The service is the data app, which ran as a rootless Podman pod on fedora (quadlets, `app.lab.example`): the app, MongoDB 4.4 and the sync worker. The app pulls one upstream feed through its own bridge; the sync worker adds the second.

## Decision

- **A full copy runs alongside the live pod**, in namespace `app` on k3s, with its own MongoDB and its own API secret. It reads the same upstream accounts, so its data is real and current, but breaking it on purpose (rollback tests, Phase 4 game days) never touches the live service. Trade-off accepted: the upstream API and the upstream API are each polled twice.
- **Images are pinned as `name:tag@sha256:digest`**, enforced by `ci/app/check-images.sh` on every PR. The pins reproduce exactly what the live pod runs (the app `28ec…`, the sync worker `5d18…`), so "the previous version" is always a specific, pullable artifact.
- **MongoDB 7.0.45 in the copy.** The app's driver (`mongodb ^5.9`) is fully compatible with server 7.0 and only partially with 8.0 (MongoDB's driver compatibility table). 5.0+ needs AVX; the VMs use `host-passthrough` and expose it.
- **Platform vs. app split.** Ansible (`ansible/cluster-access.yml`) owns the namespace, Pod Security labels and a `deployer` ServiceAccount whose Role covers only this namespace's workloads and reads exactly one Secret. The app pipeline holds only that account's kubeconfig. The k3s workflow proves the scope with `kubectl auth can-i` in both directions.
- **Secrets never pass through CI or the repo.** `ci/app/seed-secret.sh`, run once by Noel on fedora, copies the upstream API logins from the live pod's Podman secrets to the k3s Secret over SSH stdin.
- **Deploy = apply → rollout status → health check.** Healthy means the authenticated API answers and the newest upstream reading is under 10 minutes old. On any failure, `ci/app/deploy.sh` runs `rollout undo` on every workload whose generation the apply changed, waits for it, health-checks the restored version, opens an issue and fails the job. `maxUnavailable: 0` keeps the old pod serving during a bad rollout; `progressDeadlineSeconds: 180` makes a stuck rollout fail fast.
- **Hash-suffixed ConfigMaps**, so a config change rolls the pods and `rollout undo` restores the old config with the old image.

## Consequences

- The deploy logic lives in scripts, tested against a fake `kubectl` and `curl` under `bash -e -o pipefail` (19 cases, every failure path), and the suite was itself checked by breaking the scripts on purpose (5 mutations, all caught).
- After a rollback, `main` still holds the failed change; the issue says to revert it. A later unrelated deploy would re-apply it.
- The freshness check couples deploy health to upstream data: if the upstream source stops uploading, a good release fails its check. `deploy.sh` exits 2 when the restored version is also unhealthy, which points at upstream rather than the change. Phase 3 can compare against the live instance to tell the two apart.
- Single replicas on `local-path` storage: MongoDB is pinned to one node. Acceptable for a copy; Phase 4's DR drill exercises restore.
- Not yet: k3s secrets encryption at rest (`secrets-encryption`), progressive delivery (canary), a DNS record for `ns-k3s` (the health check targets Traefik with `--resolve`).

## Result, 2026-11-06

- First deploy: MongoDB 7.0.45, the app and the sync worker rolled out; health check passed with a live upstream reading.
- Deliberately broken release: same tag, nonexistent digest. It passed every static gate (render, digest policy, server-side dry-run), which is the point: only the post-deploy check can catch it. After approval, with no further input: the new pod could not pull its image, the old pod kept serving (`maxUnavailable: 0`), the rollout hit its 180 s progress deadline, `deploy.sh` ran `rollout undo deployment/app`, the restored version passed the health check, and issue #12 (`deploy-failure`) was opened. The revert PR then brought `main` back in line with the cluster.
