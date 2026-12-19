# 06 · `infra/ci-build`

| Owner | Reviewer | Depends on | Unblocks |
|---|---|---|---|
| **Houda** | Aymen | [`feat/billing`](../03-feat-billing/README.md), [`feat/inventory`](../04-feat-inventory/README.md) | [`infra/ci-gitops-bump`](../07-infra-ci-gitops-bump/README.md) |

```bash
git checkout main && git pull
git checkout -b infra/ci-build
```

## Goal
Write the CI pipeline that tests, builds and pushes Docker images for the services that changed.

## Why it matters
This is the start of the delivery chain. Aymen's next branch uses these images to update the cluster automatically.

## What to do
1. `.github/workflows/build.yml`, triggered on pull requests and on pushes to `main`.
2. Detect which services changed (for example with `dorny/paths-filter`) and build only those, using a matrix.
3. For each changed service:
   - Lint and run unit tests
   - Set up QEMU and Buildx
   - Build for `linux/amd64,linux/arm64`
   - Push to Docker Hub **only on `main`**, tagged with the short commit SHA
4. Add Docker Hub credentials as repo secrets (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`). Use an access token, not your password.
5. Use the build cache (`cache-from` / `cache-to: type=gha`) to keep builds fast.
6. Document the secrets in the README.

## Files
- `.github/workflows/build.yml`
- README section on CI secrets

## How to test
- Change only `services/inventory-api/` in a PR → only inventory builds.
- Merge to `main` → the image appears on Docker Hub with the SHA tag, for both architectures (check the tag's "OS/ARCH" list).

## Done when
- [ ] Only changed services build
- [ ] Tests run on every PR
- [ ] Images pushed only from `main`, tagged with the SHA
- [ ] Both architectures published

## Tips
- Multi-arch builds with QEMU are slow; caching matters.
- Make the workflow easy to extend: Aymen adds the AI endpoint to it later.

## Concepts you'll practice
CI, GitHub Actions, matrix builds, path filters, Docker Buildx, multi-arch images, secrets.

## Before opening the PR
- [ ] Branch created from the latest `main`, named exactly `infra/ci-build`
- [ ] Tested on your local k3d cluster (Argo pointed at this branch)
- [ ] No secrets, kubeconfigs or state files committed
- [ ] Boxes ticked in this file and in [`TASKS.md`](../../TASKS.md)
- [ ] PR description says what changed and how to test it
- [ ] **Aymen** requested as reviewer

---
[← All tasks](../README.md) · [Main README](../../README.md)
