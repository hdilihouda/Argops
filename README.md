# 15 · `llm/eval-ci`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Aymen** | Houda | [`llm/dashboard-eval`](../14-llm-dashboard-eval/README.md) | [`infra/hardening`](../17-infra-hardening/README.md) |

```bash
git checkout main && git pull
git checkout -b llm/eval-ci
```

## Goal
Run Houda's evaluation in CI, so a prompt or AI change that lowers quality can't be merged.

## Why it matters
This is the LLMOps quality gate: prompts get tested like code before they reach the cluster.

## What to do
1. New job in `.github/workflows/` triggered when `llmops/**` or `services/ai-endpoint/**` change.
2. In the job:
   - Start Ollama (service container or install it in the runner) and pull the same small model as local
   - Cache the model between runs
   - Start inventory-db with the seed data and the Inventory API (Docker Compose is the easiest)
   - Start the AI endpoint with the prompt from the PR
   - Run `run_eval --threshold <value>`
3. Write the score into the job summary (`$GITHUB_STEP_SUMMARY`), with the prompt version.
4. Make the eval job a required check on `main`.

## Files
- `.github/workflows/eval.yml`
- `llmops/eval/docker-compose.yml` (or similar)

## How to test
- Open a PR that breaks the prompt on purpose (for example remove the JSON instruction) → CI fails with a low score.
- Revert it → CI passes and shows the score in the summary.

## Done when
- [ ] Eval runs on every prompt or AI endpoint change
- [ ] Score shown in the job summary
- [ ] A bad prompt fails CI
- [ ] Required check on `main`

## Tips
- GitHub's standard runners have limited RAM; stick to the smallest model.
- Set a job timeout so a stuck model doesn't burn CI minutes.

## Concepts you'll practice
Quality gates, testing prompts in CI, service containers, caching in CI.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `llm/eval-ci`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Houda** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
