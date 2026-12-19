# 16 · `perf/load-tuning`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Aymen** | Houda | [`feat/gateway`](../05-feat-gateway/README.md), [`infra/gcp-ansible-k3s`](../09-infra-gcp-ansible-k3s/README.md), [`obs/prometheus-platform`](../10-obs-prometheus-platform/README.md), [`llm/ai-endpoint`](../13-llm-ai-endpoint/README.md) | [`infra/hardening`](../17-infra-hardening/README.md) |

```bash
git checkout main && git pull
git checkout -b perf/load-tuning
```

## Goal
Load-test the platform, show autoscaling in Grafana, tune your side's resources, and save GCP credit with a VM schedule.

## Why it matters
This proves the platform scales under load, and keeps the cloud bill inside the free credit.

## What to do
### Load and autoscaling
1. `scripts/load-test.sh` with k6 or `hey`: a few minutes of traffic on `GET /api/movies` and `POST /api/billing` through the gateway.
2. HPA panel on the Platform overview dashboard: current and desired replicas, CPU usage vs target, for gateway and inventory.
3. Run it on the **GCP cluster** and take screenshots for the docs and the demo.

### Tuning your side
4. Measure with `kubectl top` and Grafana under load, then set requests and limits for billing, RabbitMQ, the AI endpoint and the monitoring namespace (Prometheus, Loki, Alloy).

### Cost control (Terraform)
5. Add a `google_compute_resource_policy` with an instance schedule (stop at night, start in the morning, your time zone), and attach it to the VM.
6. Make sure the Compute Engine service agent has permission to start and stop the VM, or the schedule won't run.

## Files
- `scripts/load-test.sh` (+ `k6` script if used)
- `k8s/monitoring/dashboards/platform-overview.json` (HPA panel)
- resource changes in your manifests and the monitoring values
- `terraform/schedule.tf`

## How to test
- Run the load test on GCP → Grafana shows replicas going up, then back down a few minutes after.
- Check the VM status in the evening and morning: it stops and starts on schedule.

## Done when
- [ ] HPA scaling visible in Grafana on GCP
- [ ] Your side's limits set from real measurements
- [ ] VM schedule works

## Tips
- Scale-down is slow by design (default stabilization window); wait a few minutes.
- Pick a schedule that matches when you both actually work.

## Concepts you'll practice
Load testing, autoscaling, capacity planning, cloud cost optimization with Terraform.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `perf/load-tuning`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Houda** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
