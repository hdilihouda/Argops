# 18 · `docs/final`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Aymen** | Houda | [`infra/hardening`](../17-infra-hardening/README.md) | — |

```bash
git checkout main && git pull
git checkout -b docs/final
```

## Goal
Write the final documentation and prepare the demo.

## Why it matters
Recruiters read the README first. It has to show what you built, how to run it, and the proof that it works.

## What to do
1. `docs/resilience-test.md`: billing down → `BillingQueueBacklog` fires → billing restarts → queue drains, no lost orders (count orders before and after), with screenshots.
2. Update the main README:
   - How to run locally (`cluster-up.sh`) and on GCP (Terraform + Ansible)
   - How to test (curl examples, load test, eval)
   - How to tear down (and stop the VM)
   - Screenshots: Argo app tree, Platform overview, RabbitMQ, LLM dashboard, HPA scaling
3. Update the architecture diagram to show both environments (laptops with k3d, GCP VM, Tailscale, GitHub, Docker Hub).
4. Go through the Definition of done in the README with Houda and tick it.
5. **Together, after merging:** record the demo on GCP: push → CI → Argo sync → load test with HPA → billing alert → LLM dashboard with a prompt change.

## Files
- `docs/resilience-test.md`
- `README.md`
- `docs/images/` (screenshots)

## How to test
Ask someone who hasn't seen the project (or Houda, following only the README) to bring it up locally. If they get stuck, the README needs a fix.

## Done when
- [ ] Resilience write-up done
- [ ] README covers run, test, tear down, with screenshots
- [ ] Diagram shows both environments
- [ ] Definition of done ticked
- [ ] Demo recorded

## Tips
- After the demo, stop the VM, or run `terraform destroy` if you're done with the project, so the free credit isn't wasted.
- Keep the screenshots light (PNG, not huge) so the README loads fast.

## Concepts you'll practice
Technical writing, resilience testing, presenting a project.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `docs/final`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Houda** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
