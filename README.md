# 08 · `infra/gcp-terraform`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Houda** | Aymen | [`chore/setup`](../00-chore-setup/README.md) | [`infra/gcp-ansible-k3s`](../09-infra-gcp-ansible-k3s/README.md) |

```bash
git checkout main && git pull
git checkout -b infra/gcp-terraform
```

## Goal
Create the shared GCP infrastructure with Terraform: state bucket, network, firewall, service account and the VM.

## Why it matters
This is where `main` runs for both of you. Terraform makes it reproducible: you can destroy it to save credit and rebuild it in minutes.

## What to do
1. **State bucket (bootstrap):** create a GCS bucket for the Terraform state (by hand once, or with a small separate `terraform/bootstrap/`), with versioning on.
2. Main config in `terraform/`:
   ```hcl
   terraform {
     backend "gcs" {
       bucket = "<state-bucket>"
       prefix = "argops"
     }
   }
   ```
   The GCS backend locks the state, so you can't both apply at the same time.
3. Resources:
   - VPC + subnet
   - Firewall: allow SSH only from your IPs (variable); nothing else inbound. Tailscale connects outbound, so Argo and Grafana stay private.
   - Service account for the VM with minimal roles (logging and monitoring writer only)
   - Compute Engine VM: about 4 vCPU / 16 GB (for example `e2-standard-4`), Ubuntu LTS, 50 GB disk, static external IP, your SSH keys
4. Variables in `variables.tf`, values in `terraform.tfvars` (git-ignored) with a `terraform.tfvars.example`.
5. Outputs: VM external IP, SSH user, VM name (Aymen's Ansible uses them).

## Files
- `terraform/main.tf`, `network.tf`, `vm.tf`, `iam.tf`, `variables.tf`, `outputs.tf`
- `terraform/terraform.tfvars.example`
- `terraform/README.md` (how to init, plan, apply, destroy)

## How to test
```bash
cd terraform
terraform init
terraform plan
terraform apply
ssh <user>@$(terraform output -raw vm_ip)
terraform destroy   # then apply again to prove it's reproducible
```
Ask Aymen to run `terraform plan` from his laptop: it should show **no changes** (same shared state).

## Done when
- [ ] State in GCS, shared by both of you
- [ ] `apply` builds everything; `destroy` removes everything
- [ ] Only SSH open inbound, from your IPs
- [ ] VM uses its own least-privilege service account
- [ ] Outputs ready for Ansible

## Tips
- Never commit `*.tfstate` or `terraform.tfvars`.
- Use `gcloud auth application-default login` locally instead of downloading service account keys.
- Run `terraform fmt` and `terraform validate` before every PR.

## Concepts you'll practice
Infrastructure as Code, Terraform state and locking, GCP networking, firewall rules, IAM least privilege.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `infra/gcp-terraform`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Aymen** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
