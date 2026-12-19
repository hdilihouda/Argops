# 07 · `infra/ci-gitops-bump`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Aymen** | Houda | [`infra/ci-build`](../06-infra-ci-build/README.md) | [`llm/ai-endpoint`](../13-llm-ai-endpoint/README.md) |

```bash
git checkout main && git pull
git checkout -b infra/ci-gitops-bump
```

## Goal
Make CI update the image tags in Git after a build, so Argo CD deploys the new version automatically.

## Why it matters
This closes the GitOps loop: push code → image built → tag committed → Argo deploys. No one runs `kubectl`.

## What to do
1. Add a job after the build job (only on `main`) that:
   - Runs `kustomize edit set image <dockerhub-user>/argops-<service>=<dockerhub-user>/argops-<service>:<sha>` in `k8s/apps/base/`, for each service that was built
   - Commits and pushes the change with a message like `chore(deploy): bump inventory-api to <sha> [skip ci]`
2. Prevent build loops:
   - Commits pushed with the default `GITHUB_TOKEN` don't start new workflow runs, and `[skip ci]` adds a second guard
   - Ignore `k8s/**` changes in the build workflow's path filter
3. Handle the protected `main`: the bot must be allowed to push. Options: a ruleset bypass for GitHub Actions, or a deploy key with write access stored as a secret. Document which one you chose.
4. Handle race conditions: pull/rebase before pushing, and retry once if the push fails.

## Files
- `.github/workflows/build.yml` (new job) or `.github/workflows/deploy.yml`
- `k8s/apps/base/kustomization.yaml` (gets an `images:` section)

## How to test
1. Change one line in a service and merge to `main`.
2. Watch CI: build → bump commit on `main`.
3. Watch Argo: the app goes OutOfSync → Synced, and the pod runs the new tag:
   ```bash
   kubectl -n argops get deploy inventory-api -o jsonpath='{.spec.template.spec.containers[0].image}'
   ```

## Done when
- [ ] A merge to `main` ends with the new image running, no manual step
- [ ] No build loop
- [ ] The bot push works with `main` protected
- [ ] Rolling back = reverting the bump commit

## Tips
- Keep tags in `base` so both overlays (local and GCP) get the same version.
- If two services build in the same run, bump them in a single commit.

## Concepts you'll practice
GitOps loop, image promotion, Kustomize images, branch protection with bots.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `infra/ci-gitops-bump`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Houda** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
