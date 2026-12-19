# 10 · `obs/prometheus-platform`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Houda** | Aymen | [`infra/argocd`](../02-infra-argocd/README.md), [`feat/gateway`](../05-feat-gateway/README.md) | [`obs/loki-billing-argo`](../11-obs-loki-billing-argo/README.md), [`perf/load-tuning`](../16-perf-load-tuning/README.md) |

```bash
git checkout main && git pull
git checkout -b obs/prometheus-platform
```

## Goal
Install the Prometheus + Grafana stack through Argo and monitor the gateway and inventory side.

## Why it matters
This is the base of all observability. Aymen's branch plugs Loki, billing and Argo metrics into it.

## What to do
1. Argo Application for **kube-prometheus-stack** (Helm) in `k8s/monitoring/`:
   - Retention: 1–2 days, low requests and limits
   - `serviceMonitorSelectorNilUsesHelmValues: false` (and the same for rules), so Prometheus picks up ServiceMonitors from other namespaces
   - Grafana admin password from a Secret
   - Grafana dashboard sidecar on, so dashboards load from ConfigMaps
   - Sync option `ServerSideApply=true` (the CRDs are too big for normal apply)
2. ServiceMonitors for the gateway and inventory API.
3. `postgres_exporter` for inventory-db (Helm chart or Deployment) + ServiceMonitor.
4. Dashboards as code (JSON in ConfigMaps with the `grafana_dashboard: "1"` label):
   - **Platform overview**: request rate, error rate, p95 latency per service
   - **PostgreSQL**: connections, transactions, database size
5. PrometheusRules: `GatewayHighErrorRate` (5xx above 5% for 5 min), `PodCrashLooping` (3+ restarts in 10 min).

## Files
- `k8s/argocd/apps/monitoring.yaml` (updated)
- `k8s/monitoring/prometheus-stack/` (values)
- `k8s/monitoring/servicemonitors/gateway.yaml`, `inventory.yaml`
- `k8s/monitoring/exporters/inventory-db.yaml`
- `k8s/monitoring/dashboards/platform-overview.json`, `postgresql.json`
- `k8s/monitoring/rules/apps.yaml`

## How to test
```bash
kubectl -n monitoring port-forward svc/<grafana-svc> 3000:80
kubectl -n monitoring port-forward svc/<prometheus-svc> 9090
# Prometheus -> Status -> Targets: gateway, inventory, inventory-db UP
```
Alert test: make the gateway return 500s (for example point it at a wrong inventory URL) and watch `GatewayHighErrorRate` fire.

## Done when
- [ ] Stack deployed by Argo, Synced and Healthy
- [ ] Gateway, inventory and inventory-db targets UP
- [ ] Both dashboards load from Git with live data
- [ ] Both alerts fired once in a test

## Tips
- Build the dashboard in the Grafana UI first, then export the JSON into Git and delete the UI version.
- Watch RAM: this stack is the biggest user of memory after Ollama.

## Concepts you'll practice
Prometheus, ServiceMonitors, exporters, RED metrics, PromQL, Grafana dashboards as code, alert rules.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `obs/prometheus-platform`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Aymen** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
