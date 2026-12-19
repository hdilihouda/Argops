# 01 · `infra/cluster`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Aymen** | Houda | [`chore/setup`](../00-chore-setup/README.md) | [`infra/argocd`](../02-infra-argocd/README.md), [`feat/billing`](../03-feat-billing/README.md), [`feat/inventory`](../04-feat-inventory/README.md) |

```bash
git checkout main && git pull
git checkout -b infra/cluster
```

## Goal
Create the local Kubernetes cluster with k3d and the GitOps structure (app-of-apps and Kustomize) that every other branch builds on.

## Why it matters
This is the base for both environments. Every service and tool after this is deployed through the Argo Applications and Kustomize overlays you create here.

## What to do
1. Write `scripts/cluster-up.sh`:
   ```bash
   k3d cluster create argops \
     --servers 1 --agents 1 \
     --registry-create argops-registry:0.0.0.0:5050 \
     -p "8080:80@loadbalancer"
   ```
   Make it safe to run twice (skip creation if the cluster exists).
2. Create the Kustomize layout:
   ```
   k8s/apps/base/kustomization.yaml
   k8s/apps/overlays/local/kustomization.yaml
   k8s/apps/overlays/gcp/kustomization.yaml
   ```
   `base` stays empty for now; overlays point to `../../base`.
3. Create the Argo CD Applications in `k8s/argocd/`:
   - `root-app.yaml`: points at `k8s/argocd/apps/`
   - `apps/apps.yaml`: points at `k8s/apps/overlays/<env>`
   - `apps/monitoring.yaml`: points at `k8s/monitoring/`
   - `apps/llm.yaml`: points at `k8s/llm/`
4. Add the namespaces `argops`, `llm`, `monitoring` as manifests (or use `CreateNamespace=true` in each Application's `syncOptions`).

## Files
- `scripts/cluster-up.sh`
- `k8s/apps/base/`, `k8s/apps/overlays/local/`, `k8s/apps/overlays/gcp/`
- `k8s/argocd/root-app.yaml`, `k8s/argocd/apps/*.yaml`
- `k8s/namespaces.yaml` (if you don't use `CreateNamespace`)

## How to test
```bash
./scripts/cluster-up.sh
kubectl get nodes                       # 2 nodes Ready
kustomize build k8s/apps/overlays/local # no errors
kustomize build k8s/apps/overlays/gcp   # no errors
```

## Done when
- [ ] `cluster-up.sh` creates a 2-node cluster and can run twice without failing
- [ ] Kustomize base and both overlays build without errors
- [ ] Root app and three child Applications written

## Tips
- On the Mac, make sure Docker has enough memory (at least 5–6 GB).
- Keep the `targetRevision` in the root app easy to change, so Houda can pass a branch name in `infra/argocd`.

## Concepts you'll practice
k3d, K3s, Kubernetes namespaces, Kustomize base/overlays, Argo CD app-of-apps.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `infra/cluster`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Houda** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
