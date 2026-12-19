# 05 · `feat/gateway`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Houda** | Aymen | [`feat/billing`](../03-feat-billing/README.md), [`feat/inventory`](../04-feat-inventory/README.md) | [`obs/prometheus-platform`](../10-obs-prometheus-platform/README.md), [`perf/load-tuning`](../16-perf-load-tuning/README.md) |

```bash
git checkout main && git pull
git checkout -b feat/gateway
```

## Goal
Build the API Gateway: the single entry point that routes to inventory, publishes billing orders to RabbitMQ, and forwards AI questions.

## Why it matters
It connects Houda's services to Aymen's. The billing route must keep working even when the Billing API is down.

## What to do
### Code
1. Routes:
   - `/api/movies/*` → proxy to the Inventory API
   - `POST /api/billing` → validate the body, publish it to `billing_queue`, answer right away
   - `POST /api/ai/ask` → forward to the AI endpoint (return `503` with a clear message until it exists)
2. `/healthz` and `/metrics` (RED metrics per route, plus a counter of messages published).
3. Dockerfile, non-root, multi-arch.

### Kubernetes (`k8s/apps/base/gateway/`)
4. Deployment + Service + ConfigMap (upstream URLs, RabbitMQ URL from a Secret).
5. HPA: min 1, max 3, target 60% CPU.
6. Expose it: Ingress through Traefik (built into K3s) on the local overlay.

## Files
- `services/api-gateway/` (code, tests, Dockerfile)
- `k8s/apps/base/gateway/`
- Ingress in `k8s/apps/overlays/local/` (and later in `gcp/`)

## How to test
```bash
curl localhost:8080/api/movies
curl -X POST localhost:8080/api/billing -H 'content-type: application/json' \
  -d '{"user_id":"3","number_of_items":"5","total_amount":"180"}'
kubectl -n argops scale deploy billing-api --replicas=0
# POST /api/billing still answers 200
```

## Done when
- [ ] Movies CRUD works through the gateway
- [ ] `POST /api/billing` answers even when billing is down
- [ ] The order is processed once billing is back
- [ ] HPA shows real targets
- [ ] Service rules below are all ticked

### Service rules (required)
- [ ] Runs as a non-root user; `allowPrivilegeEscalation: false`; drop all capabilities
- [ ] Read-only root filesystem where possible (mount an `emptyDir` for temp files)
- [ ] CPU and memory **requests and limits**, sized from a real measurement (`kubectl top pod`)
- [ ] Liveness and readiness probes on `/healthz`
- [ ] JSON logs, following `docs/CONVENTIONS.md`

## Tips
- Make the RabbitMQ channel publish with `persistent` delivery mode and a durable queue, so messages survive a RabbitMQ restart.
- Use timeouts on proxied calls so a slow upstream doesn't block the gateway.

## Concepts you'll practice
API Gateway pattern, reverse proxy, async messaging, Ingress, HPA.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `feat/gateway`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Aymen** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
