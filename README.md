# 12 · `llm/ollama-prompts`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Houda** | Aymen | [`infra/argocd`](../02-infra-argocd/README.md) | [`llm/ai-endpoint`](../13-llm-ai-endpoint/README.md) |

```bash
git checkout main && git pull
git checkout -b llm/ollama-prompts
```

## Goal
Run Ollama inside the cluster and keep the prompt template versioned in Git.

## Why it matters
This is the AI part of the platform. Aymen's AI endpoint calls Ollama and reads the prompt you set up here.

## What to do
1. In `k8s/llm/`:
   - Ollama Deployment (`ollama/ollama` image, port `11434`)
   - PVC mounted at `/root/.ollama` so the model isn't downloaded again on every restart
   - Service `ollama.llm.svc`
   - Pull the model on startup (for example a `postStart` hook or a small Job that runs `ollama pull`)
2. Model per environment (Kustomize overlays or a ConfigMap):
   - local: a very small model (1.5B or less)
   - GCP: can be a bit bigger, since the VM has more RAM
3. Prompt in `llmops/prompts/movie-search.yaml`:
   ```yaml
   version: v1
   template: |
     You turn a user's question about movies into a JSON filter with the keys
     genre, max_duration, min_year, keywords. Answer with JSON only.
     Question: {question}
   ```
4. Generate a ConfigMap from it with a Kustomize `configMapGenerator`, so a prompt change creates a new ConfigMap and restarts the pods that use it.

## Files
- `k8s/llm/ollama/` (deployment, pvc, service)
- `k8s/llm/kustomization.yaml` (with `configMapGenerator`)
- `llmops/prompts/movie-search.yaml`

## How to test
```bash
kubectl -n llm run tmp --rm -it --image=curlimages/curl -- \
  curl -s http://ollama.llm.svc:11434/api/generate \
  -d '{"model":"<model>","prompt":"say hi","stream":false}'
kubectl -n llm delete pod -l app=ollama   # the model is still there after restart
```

## Done when
- [ ] Ollama answers inside the cluster
- [ ] Model survives a pod restart (PVC)
- [ ] Prompt ConfigMap generated from Git, with its version
- [ ] Service rules below are all ticked

### Service rules (required)
- [ ] Runs as a non-root user; `allowPrivilegeEscalation: false`; drop all capabilities
- [ ] Read-only root filesystem where possible (mount an `emptyDir` for temp files)
- [ ] CPU and memory **requests and limits**, sized from a real measurement (`kubectl top pod`)
- [ ] Liveness and readiness probes on `/healthz`
- [ ] JSON logs, following `docs/CONVENTIONS.md`

## Tips
- Ollama's memory use is mostly the model size. Set limits after you measure.
- Expect a slow first answer while the model loads.

## Concepts you'll practice
Serving an LLM in Kubernetes, model storage, prompt versioning, Kustomize configMapGenerator.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `llm/ollama-prompts`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Aymen** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
