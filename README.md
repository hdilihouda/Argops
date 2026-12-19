# 03 · `feat/billing`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Aymen** | Houda | [`infra/cluster`](../01-infra-cluster/README.md) | [`feat/gateway`](../05-feat-gateway/README.md), [`infra/ci-build`](../06-infra-ci-build/README.md), [`obs/loki-billing-argo`](../11-obs-loki-billing-argo/README.md) |

```bash
git checkout main && git pull
git checkout -b feat/billing
```

## Goal
Build the Billing API and everything it needs in Kubernetes: RabbitMQ, its own PostgreSQL database, and its manifests.

## Why it matters
This is the async half of the platform. The gateway drops orders in a queue, and billing processes them, even if it was down when they were sent.

## What to do
### Code
1. Billing API that:
   - Connects to RabbitMQ and consumes `billing_queue`
   - Parses each order (`user_id`, `number_of_items`, `total_amount`)
   - Writes it to `billing-db` (table `orders`)
   - **Acks the message only after the DB write succeeds** (no auto-ack)
   - Exposes `/healthz` (checks DB + RabbitMQ) and `/metrics` (messages processed, failures, processing time)
2. Multi-stage Dockerfile, non-root user, builds for arm64 and amd64.

### Kubernetes (`k8s/apps/base/billing/` and `k8s/apps/base/rabbitmq/`)
3. RabbitMQ StatefulSet + PVC + headless Service + Secret (user/password), with the `rabbitmq_prometheus` plugin enabled (metrics on port `15692`).
4. billing-db: PostgreSQL StatefulSet + PVC + Service + Secret.
5. Billing API Deployment + Service + ConfigMap.
6. Add all of them to `k8s/apps/base/kustomization.yaml`.

## Files
- `services/billing-api/` (code, tests, Dockerfile)
- `k8s/apps/base/rabbitmq/`
- `k8s/apps/base/billing/` (db + api)

## How to test
```bash
# with the cluster up and Argo pointing at your branch:
kubectl -n argops get pods
# publish a test message (rabbitmqadmin or a small script), then:
kubectl -n argops exec -it billing-db-0 -- psql -U <user> -c "select * from orders;"
# resilience:
kubectl -n argops scale deploy billing-api --replicas=0
# publish 3 messages
kubectl -n argops scale deploy billing-api --replicas=1
# -> the 3 orders appear in the DB
```

## Done when
- [ ] Messages are acked only after the DB write
- [ ] Orders sent while billing is down are processed after it comes back
- [ ] RabbitMQ and billing-db keep their data after `kubectl delete pod`
- [ ] Image builds for arm64 and amd64
- [ ] Service rules below are all ticked

### Service rules (required)
- [ ] Runs as a non-root user; `allowPrivilegeEscalation: false`; drop all capabilities
- [ ] Read-only root filesystem where possible (mount an `emptyDir` for temp files)
- [ ] CPU and memory **requests and limits**, sized from a real measurement (`kubectl top pod`)
- [ ] Liveness and readiness probes on `/healthz`
- [ ] JSON logs, following `docs/CONVENTIONS.md`

## Tips
- Use `prefetch` (QoS) of a small number so one pod doesn't grab the whole queue.
- Make the consumer reconnect if RabbitMQ restarts.
- Keep passwords in Secrets; put `.env.example` with fake values in the repo.

## Concepts you'll practice
Message queues, producer/consumer, at-least-once delivery, StatefulSets, PVCs, Secrets, multi-arch images.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `feat/billing`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Houda** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
