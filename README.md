# 09 · `infra/gcp-ansible-k3s`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Aymen** | Houda | [`infra/argocd`](../02-infra-argocd/README.md), [`infra/gcp-terraform`](../08-infra-gcp-terraform/README.md) | [`perf/load-tuning`](../16-perf-load-tuning/README.md), [`infra/hardening`](../17-infra-hardening/README.md) |

```bash
git checkout main && git pull
git checkout -b infra/gcp-ansible-k3s
```

## Goal
Turn Houda's GCP VM into the shared cluster with Ansible: K3s, Tailscale and Argo CD tracking `main`.

## Why it matters
After this branch, every merge to `main` runs on a real cloud cluster that you can both reach.

## What to do
1. **Inventory from Terraform:** a small script (or `terraform output -json`) that writes `ansible/inventory.ini` with the VM IP and SSH user.
2. Roles in `ansible/roles/`:
   - `tailscale`: install Tailscale and run `tailscale up` with an auth key stored in **Ansible Vault**
   - `k3s`: install K3s with the Tailscale IP added to the certificate (`--tls-san <tailscale-ip>`)
   - `argocd`: install Argo CD with the same Helm values as local (`k8s/argocd/values.yaml`) and apply the root app with `overlays/gcp` and `targetRevision: main`
   - `kubeconfig`: fetch `/etc/rancher/k3s/k3s.yaml` to your laptop and replace `127.0.0.1` with the Tailscale IP
3. Playbook `ansible/site.yml` that runs the roles in order. It must be safe to run twice.
4. Fill in `k8s/apps/overlays/gcp/` (Ingress host, any GCP-specific values).

## Files
- `ansible/site.yml`, `ansible/roles/{tailscale,k3s,argocd,kubeconfig}/`
- `ansible/group_vars/all/vault.yml` (encrypted)
- `scripts/tf-to-inventory.sh`
- `k8s/apps/overlays/gcp/`

## How to test
```bash
ansible-playbook -i ansible/inventory.ini ansible/site.yml --ask-vault-pass
ansible-playbook -i ansible/inventory.ini ansible/site.yml --ask-vault-pass  # 2nd run: no changes
export KUBECONFIG=~/.kube/argops-gcp.yaml
kubectl get nodes        # works over Tailscale
```
Houda tests it from her laptop too: Argo UI and `kubectl` both work for her.

## Done when
- [ ] One playbook run gives a working K3s + Argo CD on GCP
- [ ] Second run changes nothing
- [ ] Argo on GCP deploys `main` with `overlays/gcp`
- [ ] Both of you reach Argo and `kubectl` through Tailscale
- [ ] Secrets only in Ansible Vault

## Tips
- Share the Vault password outside Git (for example in a password manager).
- If the VM was recreated, its SSH host key changes: remove the old entry from `known_hosts`.

## Concepts you'll practice
Configuration management, Ansible roles and idempotence, Ansible Vault, K3s on a VM, private networking with Tailscale.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `infra/gcp-ansible-k3s`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Houda** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
