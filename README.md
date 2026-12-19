# 17 · `infra/hardening`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Houda** | Aymen | [`infra/gcp-ansible-k3s`](../09-infra-gcp-ansible-k3s/README.md), [`llm/eval-ci`](../15-llm-eval-ci/README.md), [`perf/load-tuning`](../16-perf-load-tuning/README.md) | [`docs/final`](../18-docs-final/README.md) |

```bash
git checkout main && git pull
git checkout -b infra/hardening
```

## Goal
Review security and resources on both sides, harden the VM, and prove both environments rebuild from nothing.

## Why it matters
This is the final quality pass before the demo. A project that rebuilds cleanly from scratch is what makes it credible.

## What to do
### Review
1. Check every workload (yours and Aymen's) against the service rules: non-root, no privilege escalation, dropped capabilities, read-only filesystem where possible, limits, probes. Fix the gaps (or open small fix PRs for Aymen's side).
2. Tune requests and limits for inventory, gateway and Ollama. Then, **with Aymen**, check that the full stack fits on an 8 GB laptop.

### VM hardening (Ansible)
3. Role `ansible/roles/hardening/`: SSH keys only (`PasswordAuthentication no`, no root login), host firewall (`ufw`: SSH + Tailscale only), automatic security updates. Add it to `site.yml`.

### Proofs
4. `docs/self-heal-test.md`: change something by hand with `kubectl edit`, show Argo reverting it, with screenshots.
5. Clean rebuild:
   - Local: `cluster-down.sh` then `cluster-up.sh` on a fresh Docker setup
   - GCP: `terraform destroy`, `terraform apply`, run the playbook → Argo redeploys `main`
   Fix anything that breaks.

## Files
- small fixes in manifests on both sides
- `ansible/roles/hardening/`, `ansible/site.yml`
- `docs/self-heal-test.md`

## How to test
```bash
kubectl get pods -A -o json | jq '.items[] | select(.spec.containers[].resources.limits == null) | .metadata.name'
# -> no app pods listed
```
Both environments come up from nothing with only the documented commands.

## Done when
- [ ] No workload missing limits, probes or the security settings
- [ ] Full stack fits 8 GB locally
- [ ] VM hardened by Ansible
- [ ] Self-heal write-up done
- [ ] Local and GCP both rebuild from nothing

## Tips
- Some third-party charts can't run read-only; note the exceptions instead of forcing them.
- Do the GCP rebuild early in the day, in case something needs fixing.

## Concepts you'll practice
Kubernetes security context, least privilege, VM hardening, reproducibility, disaster recovery.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `infra/hardening`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Aymen** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
