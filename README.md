# 02 · `infra/argocd`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Houda** | Aymen | [`infra/cluster`](../01-infra-cluster/README.md) | [`infra/gcp-ansible-k3s`](../09-infra-gcp-ansible-k3s/README.md), [`obs/prometheus-platform`](../10-obs-prometheus-platform/README.md), [`llm/ollama-prompts`](../12-llm-ollama-prompts/README.md) |

```bash
git checkout main && git pull
git checkout -b infra/argocd
```

## Goal
Install Argo CD in the local cluster from the bootstrap script, connect it to the repo, and turn on self-healing.

## Why it matters
From now on, nothing is deployed with `kubectl apply` by hand. Argo CD deploys whatever is in Git.

## What to do
1. Add an Argo CD install step to `cluster-up.sh` using the official Helm chart, with low resources:
   - Disable Dex and notifications in the Helm values (you don't need them)
   - Set low requests and limits for each component
   - Save the values in `k8s/argocd/values.yaml`
2. After install, apply `k8s/argocd/root-app.yaml`.
3. Let the root app's `targetRevision` take a parameter, so you can test your own branch:
   ```bash
   ./scripts/cluster-up.sh --branch feat/inventory
   ```
4. Sync policy on every Application:
   ```yaml
   syncPolicy:
     automated:
       prune: true
       selfHeal: true
     retry:
       limit: 5
   ```
5. Write `scripts/cluster-down.sh` that deletes the k3d cluster.
6. Print how to open the UI and get the admin password at the end of the script.

## Files
- `scripts/cluster-up.sh` (Argo part)
- `scripts/cluster-down.sh`
- `k8s/argocd/values.yaml`
- sync policy in `k8s/argocd/root-app.yaml` and `k8s/argocd/apps/*.yaml`

## How to test
```bash
./scripts/cluster-up.sh
kubectl -n argocd get pods
kubectl -n argocd port-forward svc/argocd-server 8081:443
# open https://localhost:8081 -> root app Synced + Healthy
kubectl top pods -n argocd               # total under ~600 MB
```
Self-heal test: edit a deployed object by hand with `kubectl edit`, and check that Argo puts it back within a few minutes.

## Done when
- [ ] Argo CD installed by the script, under ~600 MB RAM
- [ ] Root app and child apps Synced and Healthy
- [ ] `--branch` parameter works for local testing
- [ ] Self-heal reverts a manual change
- [ ] `cluster-down.sh` works

## Tips
- If the repo is private, Argo needs read access: add a repo credential (deploy key) as a Secret, not in Git.
- Self-heal checks every few minutes by default; that's normal.

## Concepts you'll practice
GitOps, Argo CD, Helm values, auto-sync, prune, self-heal, drift.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `infra/argocd`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Aymen** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
