# 04 · `feat/inventory`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Houda** | Aymen | [`infra/cluster`](../01-infra-cluster/README.md) | [`feat/gateway`](../05-feat-gateway/README.md), [`infra/ci-build`](../06-infra-ci-build/README.md), [`llm/ai-endpoint`](../13-llm-ai-endpoint/README.md) |

```bash
git checkout main && git pull
git checkout -b feat/inventory
```

## Goal
Build the Inventory API (movies CRUD) with its own PostgreSQL database, its manifests and an HPA.

## Why it matters
This is the core data service. The gateway and the AI endpoint both depend on it.

## What to do
### Code
1. Inventory API with:
   - `GET /api/movies`, `GET /api/movies?title=...`, `POST /api/movies`, `DELETE /api/movies`
   - `GET /api/movies/:id`, `PUT /api/movies/:id`, `DELETE /api/movies/:id`
   - Movie fields: `id`, `title`, `description`, plus `genre`, `duration_minutes` and `year` (the AI endpoint will filter on these)
   - `/healthz` (checks the DB) and `/metrics` (RED metrics per route)
2. A seed script with ~30 movies, so the AI feature has something to search.
3. Multi-stage Dockerfile, non-root, multi-arch.

### Kubernetes (`k8s/apps/base/inventory/`)
4. inventory-db: PostgreSQL StatefulSet + PVC + Service + Secret.
5. Inventory API Deployment + Service + ConfigMap.
6. HPA: min 1, max 3, target 60% CPU.
7. Add them to `k8s/apps/base/kustomization.yaml`.

## Files
- `services/inventory-api/` (code, tests, seed data, Dockerfile)
- `k8s/apps/base/inventory/` (db, api, hpa)

## How to test
```bash
kubectl -n argops port-forward svc/inventory-api 8090:<port>
curl -X POST localhost:8090/api/movies -H 'content-type: application/json' \
  -d '{"title":"Arrival","description":"...","genre":"sci-fi","duration_minutes":116,"year":2016}'
curl 'localhost:8090/api/movies?title=Arr'
kubectl -n argops get hpa              # TARGETS shows a %, not <unknown>
```

## Done when
- [ ] All CRUD routes work, with tests
- [ ] Seed data loads
- [ ] Data survives `kubectl delete pod inventory-db-0`
- [ ] HPA shows real CPU targets
- [ ] Service rules below are all ticked

### Service rules (required)
- [ ] Runs as a non-root user; `allowPrivilegeEscalation: false`; drop all capabilities
- [ ] Read-only root filesystem where possible (mount an `emptyDir` for temp files)
- [ ] CPU and memory **requests and limits**, sized from a real measurement (`kubectl top pod`)
- [ ] Liveness and readiness probes on `/healthz`
- [ ] JSON logs, following `docs/CONVENTIONS.md`

## Tips
- HPA needs CPU **requests** set, or it shows `<unknown>`.
- K3s ships metrics-server, so `kubectl top` and HPA work without extra install.

## Concepts you'll practice
REST APIs, PostgreSQL, StatefulSets, HPA, resource requests.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `feat/inventory`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Aymen** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
