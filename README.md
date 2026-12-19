# 14 · `llm/dashboard-eval`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Houda** | Aymen | [`obs/loki-billing-argo`](../11-obs-loki-billing-argo/README.md), [`llm/ai-endpoint`](../13-llm-ai-endpoint/README.md) | [`llm/eval-ci`](../15-llm-eval-ci/README.md) |

```bash
git checkout main && git pull
git checkout -b llm/dashboard-eval
```

## Goal
Build the LLM dashboard and alert, and the evaluation set that measures answer quality.

## Why it matters
LLMOps means you can see how each prompt version behaves in production and prove a change is better before shipping it.

## What to do
### Dashboard and alert
1. **LLM dashboard** (JSON in Git):
   - Requests, p95 latency, tokens per request, split by `prompt_version`
   - Invalid-output rate and empty-result rate per version
   - Annotations on Argo CD deploys (from the Argo sync metrics), so you can see when a new version landed
   - **Logs panel** with a LogQL query showing invalid model outputs from the AI endpoint
2. PrometheusRule `LLMHighLatency`: p95 above your threshold for 10 minutes.

### Evaluation
3. `llmops/eval/questions.yaml`: 20+ questions with the movies you expect, based on the inventory seed data, for example:
   ```yaml
   - question: "a sci-fi movie under 2 hours"
     expected_ids: [3, 7]
   ```
4. `llmops/eval/run_eval.py` (or same language as the services): sends each question to the AI endpoint (or straight to Ollama with the prompt), compares results, prints accuracy and exits non-zero below a `--threshold`.

## Files
- `k8s/monitoring/dashboards/llm.json`
- `k8s/monitoring/rules/llm.yaml`
- `llmops/eval/questions.yaml`, `llmops/eval/run_eval.*`, `llmops/eval/README.md`

## How to test
- Change the prompt version to `v2` with a small edit → after Argo syncs, the dashboard shows a new `v2` line.
- `run_eval --threshold 0.7` prints a score and the right exit code.

## Done when
- [ ] LLM dashboard loads from Git, split by prompt version
- [ ] Deploy annotations and logs panel work
- [ ] `LLMHighLatency` fired once in a test
- [ ] Eval script prints a score and fails below the threshold

## Tips
- Mix easy and tricky questions in the eval set (synonyms, no results, several filters).
- Keep expected results tied to the seed data, so the eval is repeatable.

## Concepts you'll practice
LLMOps, evaluation sets, quality metrics, prompt version comparison, LogQL.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `llm/dashboard-eval`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Aymen** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
