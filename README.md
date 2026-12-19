# 11 · `obs/loki-billing-argo`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Aymen** | Houda | [`feat/billing`](../03-feat-billing/README.md), [`obs/prometheus-platform`](../10-obs-prometheus-platform/README.md) | [`llm/dashboard-eval`](../14-llm-dashboard-eval/README.md) |

```bash
git checkout main && git pull
git checkout -b obs/loki-billing-argo
```

## Goal
Add centralized logs with Loki, and monitor the billing side, RabbitMQ and Argo CD.

## Why it matters
Metrics tell you something is wrong; logs tell you why. And the Argo dashboard shows the GitOps side of the story.

## What to do
1. **Loki** (Helm, single-binary mode, filesystem storage, short retention) through Argo.
2. **Grafana Alloy** (Helm) collecting logs from every pod and sending them to Loki.
3. Add Loki as a Grafana datasource (in the kube-prometheus-stack values).
4. ServiceMonitors for the Billing API and RabbitMQ (port `15692`).
5. `postgres_exporter` for billing-db + ServiceMonitor.
6. ServiceMonitor for Argo CD metrics.
7. Dashboards as code:
   - **RabbitMQ**: queue depth, publish and consume rates, unacked messages, plus a **logs panel** showing billing errors (LogQL: `{namespace="argops", app="billing-api"} |= "error"`)
   - **Argo CD**: sync status, app health, sync history
8. PrometheusRules: `BillingQueueBacklog` (`billing_queue` above 50 for 5 min) and `ArgoAppOutOfSync` (out of sync for 15 min).

## Files
- `k8s/monitoring/loki/`, `k8s/monitoring/alloy/`
- `k8s/monitoring/servicemonitors/billing.yaml`, `rabbitmq.yaml`, `argocd.yaml`
- `k8s/monitoring/exporters/billing-db.yaml`
- `k8s/monitoring/dashboards/rabbitmq.json`, `argocd.json`
- `k8s/monitoring/rules/queue-argo.yaml`

## How to test
- Grafana → Explore → Loki: `{namespace="argops"}` shows logs from all services.
- Prometheus targets: billing, RabbitMQ, billing-db, Argo CD UP.
- Scale billing to 0, send 60 orders through the gateway → `BillingQueueBacklog` fires; scale back up → it resolves.

## Done when
- [ ] Logs from every pod searchable in Grafana
- [ ] Billing, RabbitMQ, billing-db and Argo targets UP
- [ ] RabbitMQ and Argo dashboards load from Git
- [ ] Both alerts fired once in a test

## Tips
- JSON logs (from the conventions) let you filter by field in LogQL with `| json`.
- Keep Loki retention short; logs fill the disk fast.

## Concepts you'll practice
Centralized logging, Loki, LogQL, Grafana Alloy, queue monitoring, GitOps observability.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `obs/loki-billing-argo`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Houda** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
