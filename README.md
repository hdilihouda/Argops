# 00 · `chore/setup`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Aymen & Houda** | each other | — | [`infra/cluster`](../01-infra-cluster/README.md), [`infra/gcp-terraform`](../08-infra-gcp-terraform/README.md) |

```bash
git checkout main && git pull
git checkout -b chore/setup
```

## Goal
Set up everything the two of you share before any code: the repo, the GCP project, Tailscale, and the conventions every service must follow.

## Why it matters
Both of you build services that talk to each other. If ports, env vars, health checks and metrics aren't agreed first, nothing will connect later.

## What to do
### Aymen
1. Create the `argops` repo on GitHub.
2. Protect `main`: require a pull request with 1 approval, no direct pushes.
3. Add Houda as a collaborator.
4. Create a Tailscale account (free plan) and invite Houda.

### Houda
1. Create the folder skeleton from the [main README](../../README.md#repository-structure) (add a `.gitkeep` in empty folders).
2. Add a `.gitignore` (Terraform state, `.env`, kubeconfig files, `node_modules`, `__pycache__`, etc.).

### Whoever owns the card
1. Create a GCP project (for example `argops-<random>`) on the $300 free trial.
2. Give the other person IAM access (`Editor` is fine for this project).
3. Create a **budget alert** in Billing (for example at $50, $150, $250).

### Together
Write `docs/CONVENTIONS.md` and agree on:
- Language and framework for the services (same for all, or one per person)
- Port numbers for each service
- Environment variable names (`DB_HOST`, `DB_PORT`, `RABBITMQ_URL`, `OLLAMA_URL`, ...)
- `/healthz`: returns `200` + `{"status":"ok"}` when the service and its dependencies are reachable
- `/metrics`: Prometheus format, metric names `http_requests_total`, `http_request_duration_seconds` with labels `method`, `route`, `status`
- Log format: JSON with `timestamp`, `level`, `service`, `message`
- RabbitMQ queue name: `billing_queue`
- Docker image names: `<dockerhub-user>/argops-<service>`

## Files
- `.gitignore`
- folder skeleton with `.gitkeep` files
- `docs/CONVENTIONS.md`

## How to test
- Each of you pushes a test branch and opens a PR. Merging without approval must be blocked.
- Each of you can open the GCP project in the console.
- Both devices show up in the Tailscale admin page.

## Done when
- [ ] Repo created, `main` protected, both collaborators
- [ ] Skeleton and `.gitignore` merged
- [ ] GCP project with IAM for both and a budget alert
- [ ] Tailscale account shared
- [ ] `docs/CONVENTIONS.md` merged

## Tips
- Don't skip the conventions. Ten minutes here saves hours of debugging later.
- Never commit secrets. Use `.env.example` files with fake values.

## Concepts you'll practice
Git branch protection, team conventions, cloud project setup, IAM, cost control.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `chore/setup`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **The other person** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
