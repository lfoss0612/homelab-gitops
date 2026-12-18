# Upgrade risk notes per app

The apps that need care when their chart is bumped. `scripts/chart-outdated.py` reads this table
(the app name is the Argo CD Application name), orders its output by tier, and prints the note;
the `chart-upgrade` skill points here so the checklist does not rely on memory.

Tiers say the order to upgrade in and how much ceremony to use:

1. routine: bump, render diff, sync, check pods
2. care: a diff that touches selectors, CRDs, NetworkPolicies or RBAC is likely; read the notes
3. data or platform: a backup first (`scripts/backup-before-upgrade.sh`), one at a time, verify
   data afterwards
4. last: upgrade everything else first, export first, and expect the UI to blip

`-` means the app's version is set by another component and is not reported as "behind" (rancher-webhook follows Rancher); it moves in the same change as that component.

| App | Tier | Care |
|---|---|---|
| `mcp-kubernetes` | 1 | OCI chart (ghcr.io); 0.1.3 to 0.2.0 was a plain image tag change (templates identical). Binds the `edit` ClusterRole read/write: check `mcp-k8s` pod is Ready and LiteLLM still lists its tools |
| `pgadmin` | 1 | `*` target revision: the live version is the one Argo resolved; pin it when bumping |
| `zabbix-proxy-agent` | 1 | Check the agent still reports to the proxy afterwards |
| `metal` | 2 | `*` target revision, as above. Check the IPAddressPool and L2Advertisement survive |
| `cert-manager` | 2 | CRDs: confirm they are established before the sync finishes; check Certificates renew. Manual sync. v1.22 webhook rejects duplicate dnsNames/ipAddresses and a renewBefore under 5 min on edit |
| `langflow-ide` | 2 | Check the Postgres connection and the persistent volume after the sync. 1.14 retired the ALTK Agent, Chroma Vector Store and Local DB components: open any flow that uses them first |
| `litellm` | 2 | OCI chart (ghcr.io), pinned in `argocd/litellm/litellm.yaml`; when the app is ahead of the chart, `image.tag` there sets the proxy and the migrations Job together. The migrations Job (PreSync hook) runs one-way Prisma migrations, and the model catalogue lives in its Postgres (`store_model_in_db`, outside git), so a Longhorn backup of `data-litellm-postgresql-0` comes first. Read every "Action required" item in the release notes: most concern DB-stored models and keys, not git |
| `open-webui` | 2 | The app migrates the `openwebui` Yugabyte database one-way on first start: ysql dump plus the open-webui Longhorn backup first. Ollama model volume is huge: never part of a backup; check the GPU is still seen |
| `rancher-monitoring` | 2 | Bump together with `rancher-monitoring-crd`; large CRDs need `ServerSideApply` |
| `rancher-monitoring-crd` | 2 | Bump together with `rancher-monitoring` |
| `rancher-webhook` | - | follows Rancher: its version is set by the Rancher release, so bump `targetRevision` in `argocd/cattle-system/rancher-webhook.yaml` together with the Rancher upgrade, never on its own |
| `system-upgrade-controller` | 2 | Rancher 2.15 took over this chart; the plan must not drain (Longhorn PDB hangs) |
| `vllm` | 2 | Local chart (`charts/vllm`); image tag in its `values.yaml`. Parked at 0 replicas by the Rancher UI (Argo ignores `/spec/replicas` from that manager), so a bump does not start it. The GPU is shared with Ollama: keep the fixed `gpuMemoryUtilization` budget and `--no-enable-extensible-kv-cache` (v0.34+ otherwise sizes the KV cache from whatever is free) |
| `gpu-operator` | 3 | After a driver or kernel change run `nvidia-smi` and check the operator pods and Ollama |
| `rancher` | 3 | Read the notes for removed ServiceAccounts and bundled charts it takes over; watch the per-node pod limit for a burst of helm-operation pods. Manual sync. A minor bump moves `rancher-webhook` (pinned by Rancher's build.yaml `webhookVersion`), `system-upgrade-controller` and `rancher-monitoring(-crd)` to the next 1xx line in the same PR: those auto-sync at merge, so sync Rancher right after. Restore point: etcd snapshot (`k8s-pre-upgrade-backup.yml -e k8s_prebackup_etcd=true`) |
| `longhorn` | 3 | Backups first. The engine upgrade comes after the chart: `scripts/longhorn-engine-upgrade.sh` |
| `yugabyte` | 3 | Logical dump first (`--ysql-dump`) plus the yugabytedb Longhorn backups; StatefulSet selectors are immutable (`--cascade=orphan` delete). RF=1, so every rollout is downtime for Open WebUI and the other YSQL users. A new release line needs `yb-admin finalize_upgrade` (promote AutoFlags + upgrade YSQL) after a soak; rollback is only possible before that. 2026.1+ charts default to non-root (uid 10001): we pin root in the values until a deliberate migration |
| `mongodb` | 3 | Paused (replicas 0) while MongoDB 8 cannot run on kernel 6.19 or newer; do not unpause by accident |
| `argocd` | 4 | Export first (`--argocd-export`) and upgrade last; the UI drops while it restarts; keep NetworkPolicies off |

Apps whose chart lives in this repository (`comfyui-gui`, `postgrest`, `vllm`, `mongodb`) are not
compared against a repository; change them like any other manifest.
