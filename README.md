# 13 · `llm/ai-endpoint`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Aymen** | Houda | [`feat/inventory`](../04-feat-inventory/README.md), [`infra/ci-gitops-bump`](../07-infra-ci-gitops-bump/README.md), [`llm/ollama-prompts`](../12-llm-ollama-prompts/README.md) | [`llm/dashboard-eval`](../14-llm-dashboard-eval/README.md), [`perf/load-tuning`](../16-perf-load-tuning/README.md) |

```bash
git checkout main && git pull
git checkout -b llm/ai-endpoint
```

## Goal
Build the AI endpoint: it turns a question into a filter with Ollama, searches the Inventory API, and exports LLM metrics.

## Why it matters
This is the feature the LLMOps work is built around. It must only return real movies, and every request must be measurable.

## What to do
### Code
1. `POST /ask` with `{"question": "a sci-fi movie under 2 hours"}`.
2. Flow:
   1. Read the prompt template and version from the ConfigMap (env vars or a mounted file)
   2. Call Ollama with JSON output (`"format": "json"`)
   3. Validate the JSON against a schema; if it's invalid, retry once, then return a clear error
   4. Query the Inventory API with the filter
   5. Return the matching movies and a short sentence built from them. Never let the model invent titles.
3. Metrics on `/metrics`:
   - `llm_requests_total{model, prompt_version, status}`
   - `llm_request_duration_seconds{model, prompt_version}` (histogram)
   - `llm_tokens_total{model, prompt_version, direction}` (from Ollama's `prompt_eval_count` and `eval_count`)
   - `llm_invalid_output_total{prompt_version}`
   - `llm_empty_result_total{prompt_version}`
4. Log every request in JSON with `prompt_version`, latency and whether the output was valid.

### Delivery
5. Dockerfile, manifests in `k8s/apps/base/ai-endpoint/`, add it to the CI build matrix.
6. ServiceMonitor in `k8s/monitoring/servicemonitors/ai-endpoint.yaml`.

## Files
- `services/ai-endpoint/` (code, tests, Dockerfile)
- `k8s/apps/base/ai-endpoint/`
- `.github/workflows/build.yml` (add the service)
- `k8s/monitoring/servicemonitors/ai-endpoint.yaml`

## How to test
```bash
curl -X POST localhost:8080/api/ai/ask -H 'content-type: application/json' \
  -d '{"question":"a sci-fi movie under 2 hours"}'
# every returned id exists in GET /api/movies
```
Prometheus: `llm_requests_total` and `llm_tokens_total` have data.

## Done when
- [ ] Answers only contain movies from the DB
- [ ] Invalid model output is handled, not passed to the user
- [ ] All five LLM metrics exported with labels
- [ ] Built by CI, deployed by Argo
- [ ] Service rules below are all ticked

### Service rules (required)
- [ ] Runs as a non-root user; `allowPrivilegeEscalation: false`; drop all capabilities
- [ ] Read-only root filesystem where possible (mount an `emptyDir` for temp files)
- [ ] CPU and memory **requests and limits**, sized from a real measurement (`kubectl top pod`)
- [ ] Liveness and readiness probes on `/healthz`
- [ ] JSON logs, following `docs/CONVENTIONS.md`

## Tips
- Set a timeout on the Ollama call; small models on CPU can be slow.
- Unit-test the validation and the filter logic with a fake Ollama response, so tests don't need a model.

## Concepts you'll practice
LLM integration, structured output, guardrails against made-up answers, custom Prometheus metrics, LLM observability.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `llm/ai-endpoint`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Houda** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
