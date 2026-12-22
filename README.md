# ArgOps

> A GitOps-managed microservices platform on Kubernetes, with full observability and an LLM feature run the LLMOps way.

ArgOps is a rebuild of the Zone01 **orchestrator** project (a movie inventory and billing system on K3s). It adds four things the original didn't have:

1. **GitOps with Argo CD**: Git is the single source of truth, and the cluster syncs itself to match.
2. **Observability with the Grafana stack**: metrics, logs, dashboards and alerts for every service.
3. **LLMOps**: an AI endpoint served by a local model, with versioned prompts and its own metrics and dashboard.
4. **A shared cloud environment on GCP**: provisioned with Terraform and configured with Ansible, so the team works on one shared cluster.

The goal is a project that shows the full path a real platform team owns: **code → CI → GitOps → Kubernetes on the cloud → monitoring → AI in production**.

---

## Table of contents

- [Architecture](#architecture)
- [Environments](#environments)
- [Tech stack](#tech-stack)
- [Tools and concepts](#tools-and-concepts)
- [Services](#services)
- [Requirements](#requirements)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Order of work](#order-of-work)
- [Dashboards and alerts](#dashboards-and-alerts)
- [LLMOps](#llmops)
- [Resource budget](#resource-budget)
- [Definition of done](#definition-of-done)
- [Bonus](#bonus)
- [Credits](#credits)

---

## Architecture

```mermaid
flowchart LR
    dev[Developer] -->|git push| gh[GitHub repo]
    gh --> ci[GitHub Actions<br/>build, test, push image,<br/>bump image tag]
    ci --> hub[(Docker Hub)]
    ci -->|commit new tag| gh
    gh -->|watched by| argo[Argo CD]

    subgraph k3s[K3s cluster]
        argo --> apps
        argo --> mon
        argo --> llm

        subgraph apps[Namespace: argops]
            gw[API Gateway] --> inv[Inventory API]
            gw -->|publish| mq[(RabbitMQ)]
            mq --> bill[Billing API]
            inv --> invdb[(inventory-db<br/>PostgreSQL)]
            bill --> billdb[(billing-db<br/>PostgreSQL)]
            gw --> ai[AI endpoint]
        end

        subgraph llm[Namespace: llm]
            ollama[Ollama<br/>small model]
        end

        subgraph mon[Namespace: monitoring]
            prom[Prometheus] --> graf[Grafana]
            loki[Loki] --> graf
            alloy[Grafana Alloy] --> loki
            am[Alertmanager]
        end

        ai --> ollama
    end

    prom -.scrapes.-> apps
    prom -.scrapes.-> llm
    prom -.scrapes.-> argo
```

---

## Environments

| Environment | Where | Who uses it | Argo CD tracks | Kustomize overlay |
|---|---|---|---|---|
| **Local** | k3d on each laptop | Each developer, alone | Your own feature branch | `overlays/local` |
| **Shared** | K3s on one GCP VM | Both developers | `main` | `overlays/gcp` |

- Test your branch on your local cluster first. Once it's merged to `main`, Argo CD deploys it to the shared GCP cluster, where everyone's services run together.
- The GCP VM is created with **Terraform** (state stored in a GCS bucket so both developers share it) and configured with **Ansible** (K3s, Tailscale, Argo CD bootstrap).
- Argo CD, Grafana and the API are reached privately through **Tailscale**. No admin port is open to the internet.
- The VM is stopped outside working hours, and a budget alert protects the $300 free-trial credit.

---

## Tech stack

| Area | Tool |
|---|---|
| Cluster | K3s (locally with **k3d**, shared on a GCP VM) |
| Cloud | Google Cloud (Compute Engine, VPC, Cloud Storage for Terraform state, budget alerts) |
| Infrastructure as Code | Terraform |
| Configuration management | Ansible |
| Private access | Tailscale |
| Packaging | Docker, Kustomize and/or Helm |
| CI | GitHub Actions |
| CD / GitOps | Argo CD (app-of-apps pattern) |
| Messaging | RabbitMQ |
| Databases | PostgreSQL (one per service) |
| Metrics | Prometheus (kube-prometheus-stack) |
| Logs | Loki + Grafana Alloy |
| Dashboards | Grafana |
| Alerts | Alertmanager |
| LLM serving | Ollama |
| Autoscaling | HorizontalPodAutoscaler |
| Secrets | Kubernetes Secrets (Sealed Secrets as a bonus) |

---

## Tools and concepts

### Tools

| Category | Tools |
|---|---|
| Cloud | Google Cloud (Compute Engine, VPC, firewall, Cloud Storage, IAM, budget alerts) |
| Infrastructure as Code | Terraform |
| Configuration management | Ansible, Ansible Vault |
| Networking | Tailscale, Traefik (Ingress, built into K3s) |
| Containers | Docker, Docker Buildx, Docker Hub, Docker Compose |
| Kubernetes | K3s, k3d, kubectl, Kustomize, Helm, metrics-server |
| CI/CD | GitHub Actions, Argo CD |
| Data | PostgreSQL, RabbitMQ |
| Metrics | Prometheus (kube-prometheus-stack), postgres_exporter, RabbitMQ Prometheus plugin |
| Logs | Loki, Grafana Alloy |
| Dashboards and alerts | Grafana, Alertmanager |
| AI | Ollama, a small open model |
| Testing | k6 or hey, eval script |
| Version control | Git, GitHub |

### Concepts

Each concept, what it means here, and the branch where you'll find it (see [`tasks/`](tasks/README.md)).

#### Cloud and infrastructure
| Concept | In ArgOps | Branch |
|---|---|---|
| Infrastructure as Code | The GCP network, firewall and VM are defined in Terraform files, not clicked in the console | `infra/gcp-terraform` |
| Shared remote state with locking | Terraform state lives in a GCS bucket, so both developers share it and can't apply at the same time | `infra/gcp-terraform` |
| Least privilege | The VM's service account and the firewall allow only what's needed | `infra/gcp-terraform` |
| Private access | Argo CD and Grafana are reached through Tailscale, not exposed to the internet | `infra/gcp-ansible-k3s` |
| Configuration management | Ansible installs K3s, Tailscale and Argo CD on the VM | `infra/gcp-ansible-k3s` |
| Idempotence | Running the playbook or `cluster-up.sh` twice changes nothing the second time | `infra/cluster`, `infra/gcp-ansible-k3s` |
| Secrets management | Credentials live in Kubernetes Secrets, GitHub secrets and Ansible Vault, never in Git | several |
| Cloud cost control | Budget alerts, a VM schedule that stops it at night, `terraform destroy` when done | `chore/setup`, `perf/load-tuning` |

#### Kubernetes
| Concept | In ArgOps | Branch |
|---|---|---|
| Deployments vs StatefulSets | Stateless APIs use Deployments; databases and RabbitMQ use StatefulSets | `feat/billing`, `feat/inventory` |
| Persistent storage | PVCs keep database, queue and model data when pods restart | `feat/billing`, `feat/inventory`, `llm/ollama-prompts` |
| ConfigMaps and Secrets | Config and credentials are injected into pods, not baked into images | all service branches |
| Health probes | Liveness and readiness probes on `/healthz` | all service branches |
| Requests and limits | Every container has measured CPU and memory requests and limits | all service branches, `infra/hardening` |
| Horizontal autoscaling | HPA adds gateway and inventory pods under load | `feat/inventory`, `feat/gateway`, `perf/load-tuning` |
| Namespaces | Apps, LLM, monitoring and Argo CD are kept apart | `infra/cluster` |
| Multi-environment config | Kustomize `base` plus `local` and `gcp` overlays | `infra/cluster` |
| Ingress | Traefik routes outside traffic to the gateway | `feat/gateway` |

#### CI/CD and GitOps
| Concept | In ArgOps | Branch |
|---|---|---|
| Continuous integration | Every PR is linted, tested and built | `infra/ci-build` |
| Monorepo builds | Only the services that changed are built | `infra/ci-build` |
| Multi-arch images | Images run on both the Mac (arm64) and GCP (amd64) | `infra/ci-build` |
| Immutable tags | Images are tagged with the commit SHA, never `latest` | `infra/ci-build` |
| GitOps | Git is the single source of truth; the cluster syncs itself to it | `infra/argocd` |
| App-of-apps | One root Argo Application deploys all the others | `infra/cluster` |
| Self-healing and drift correction | Argo reverts any manual change made with `kubectl` | `infra/argocd`, `infra/hardening` |
| Automated image promotion | CI commits the new image tag, and Argo deploys it | `infra/ci-gitops-bump` |
| Rollback | Going back to a previous version = reverting a commit | `infra/ci-gitops-bump` |
| Code review workflow | Protected `main`, feature branches, pull requests reviewed by the other developer | all branches |

#### Microservices
| Concept | In ArgOps | Branch |
|---|---|---|
| API Gateway pattern | One entry point routes requests to the right service | `feat/gateway` |
| REST CRUD | The Inventory API creates, reads, updates and deletes movies | `feat/inventory` |
| Asynchronous messaging | The gateway publishes orders to RabbitMQ; billing consumes them later | `feat/gateway`, `feat/billing` |
| At-least-once delivery | A message is acked only after the database write, so no order is lost | `feat/billing` |
| Database per service | Inventory and billing each have their own PostgreSQL | `feat/billing`, `feat/inventory` |

#### Observability
| Concept | In ArgOps | Branch |
|---|---|---|
| Metrics, logs and alerts | Prometheus for metrics, Loki for logs, Alertmanager for alerts | `obs/prometheus-platform`, `obs/loki-billing-argo` |
| RED metrics | Rate, errors and duration for every service | `obs/prometheus-platform` |
| Service discovery | ServiceMonitors tell Prometheus what to scrape | `obs/prometheus-platform`, `obs/loki-billing-argo` |
| Exporters | PostgreSQL and RabbitMQ expose metrics through exporters and plugins | `obs/prometheus-platform`, `obs/loki-billing-argo` |
| PromQL and LogQL | Query languages for metrics and logs in dashboards and alerts | `obs/*`, `llm/dashboard-eval` |
| Structured logging | All services log in JSON, so logs can be filtered by field | `chore/setup`, all service branches |
| Dashboards and alerts as code | Grafana dashboards and alert rules are stored in Git and deployed by Argo | `obs/*`, `llm/dashboard-eval` |

#### LLMOps
| Concept | In ArgOps | Branch |
|---|---|---|
| Serving an LLM in Kubernetes | Ollama runs in the cluster with its model on a PVC | `llm/ollama-prompts` |
| Structured output | The model answers in JSON, which is validated against a schema | `llm/ai-endpoint` |
| Guardrails | Answers only contain movies that exist in the database | `llm/ai-endpoint` |
| Prompt versioning | Prompts live in Git with a version, deployed as a ConfigMap | `llm/ollama-prompts` |
| LLM observability | Latency, tokens, invalid outputs and empty results per prompt version | `llm/ai-endpoint`, `llm/dashboard-eval` |
| Evaluation sets | A fixed list of questions with expected answers gives an accuracy score | `llm/dashboard-eval` |
| Quality gates | CI fails if a prompt or code change lowers the score | `llm/eval-ci` |

#### Reliability and security
| Concept | In ArgOps | Branch |
|---|---|---|
| Resilience testing | Billing goes down, an alert fires, it comes back, no order is lost | `docs/final` |
| Load testing | Traffic is generated to prove autoscaling works | `perf/load-tuning` |
| Capacity planning | Limits are set from real measurements to fit 8 GB locally | `perf/load-tuning`, `infra/hardening` |
| Container hardening | Non-root, no privilege escalation, dropped capabilities, read-only filesystem | all service branches, `infra/hardening` |
| VM hardening | SSH keys only, host firewall, automatic security updates | `infra/hardening` |
| Reproducibility | Both environments can be rebuilt from nothing with the documented commands | `infra/hardening` |

#### Teamwork
| Concept | In ArgOps | Branch |
|---|---|---|
| Work split with dependencies | 19 branches with owners, reviewers and dependencies | [`TASKS.md`](TASKS.md) |
| Separate dev environments + shared cluster | Each developer tests on k3d; `main` runs on GCP | [Environments](#environments) |
| Shared conventions | Ports, env vars, health checks, metrics and logs agreed up front | `chore/setup` |

---

## Services

### API Gateway
- Single entry point for the platform.
- `/api/movies/*` is proxied to the Inventory API.
- `POST /api/billing` publishes the order to the RabbitMQ `billing_queue`. It answers right away, even if the Billing API is down.
- `POST /api/ai/ask` is forwarded to the AI endpoint.
- Exposes `/metrics` and `/healthz`.

### Inventory API
- CRUD for movies: `GET/POST/DELETE /api/movies`, `GET/PUT/DELETE /api/movies/:id`, and `GET /api/movies?title=...`.
- Stores data in `inventory-db`.
- Exposes `/metrics` and `/healthz`.

### Billing API
- Consumes orders from `billing_queue` and writes them to `billing-db`.
- Messages are acknowledged only after the database write succeeds, so no order is lost if the pod dies.
- Exposes `/metrics` and `/healthz`.

### AI endpoint
- Takes a natural-language question about the catalog, such as *"a sci-fi movie under 2 hours"*.
- Uses the model to turn the question into a structured filter (genre, duration, keywords), runs it against the Inventory API, and returns the matching movies plus a short answer.
- Reads its prompt template and prompt version from a ConfigMap that lives in Git.
- Exposes LLM metrics on `/metrics` (see [LLMOps](#llmops)).

### Ollama
- Serves one small model (1.5B–3B parameters) inside the cluster.
- Model files are kept on a PersistentVolumeClaim so they aren't downloaded again on every restart.

---

## Requirements

### Functional
- [ ] All CRUD routes on movies work through the gateway.
- [ ] Billing orders sent while the Billing API is stopped get processed once it comes back.
- [ ] The AI endpoint answers catalog questions using **only** movies that exist in the database (no invented titles).
- [ ] Every service has a working `/healthz` used by liveness and readiness probes.

### Kubernetes
- [ ] Each component has its own manifests: Deployment or StatefulSet, Service, ConfigMap and Secret.
- [ ] Databases and RabbitMQ run as **StatefulSets** with PersistentVolumeClaims.
- [ ] Gateway and Inventory API have an **HPA** (for example min 1, max 3, target 60% CPU).
- [ ] Every container has resource **requests and limits**.
- [ ] No credentials in plain text in Git. Use Secrets, and Sealed Secrets for the bonus.
- [ ] Separate namespaces: `argops`, `llm`, `monitoring`, `argocd`.

### CI
- [ ] On each push to `main`, GitHub Actions lints, tests, builds and pushes an image for each changed service.
- [ ] Images are tagged with the commit SHA. Never deploy `latest`.
- [ ] The pipeline commits the new tag to the manifests, which triggers Argo CD.

### GitOps
- [ ] Argo CD is installed with only the components it needs.
- [ ] A single **root Application** (app-of-apps) deploys everything: apps, monitoring and llm.
- [ ] Auto-sync, prune and **self-heal** are on. A manual `kubectl edit` gets reverted.
- [ ] Rolling back means reverting a commit.

### Observability
- [ ] kube-prometheus-stack installed through Argo CD.
- [ ] A **ServiceMonitor** for each app, plus RabbitMQ and PostgreSQL exporters.
- [ ] Logs from all pods searchable in Grafana through Loki.
- [ ] Dashboards provisioned as code (JSON in Git), not created by hand.
- [ ] At least four alert rules (see below).

### LLMOps
- [ ] Prompt template and version kept in Git and deployed through Argo CD.
- [ ] LLM metrics exported and shown on a dedicated dashboard.
- [ ] An evaluation script runs in CI against a fixed set of test questions and fails the pipeline below a quality threshold.

---

## Repository structure

```
argops/
├── README.md
├── services/
│   ├── api-gateway/
│   ├── inventory-api/
│   ├── billing-api/
│   └── ai-endpoint/
├── k8s/
│   ├── apps/                 # gateway, inventory, billing, ai, rabbitmq, databases
│   │   ├── base/
│   │   └── overlays/
│   │       ├── local/        # k3d on laptops
│   │       └── gcp/          # shared GCP cluster
│   ├── llm/                  # ollama deployment, pvc, service
│   ├── monitoring/           # helm values, servicemonitors, alert rules, dashboards
│   └── argocd/
│       ├── root-app.yaml     # app-of-apps
│       └── apps/             # one Application per folder above
├── terraform/                # GCP network, firewall, VM, state bucket, budget
├── ansible/                  # K3s, Tailscale, Argo CD bootstrap, VM hardening
├── llmops/
│   ├── prompts/              # prompt templates, versioned
│   └── eval/                 # test questions and eval script
├── .github/workflows/        # CI pipelines
└── scripts/
    ├── cluster-up.sh         # create k3d cluster and bootstrap Argo CD
    ├── cluster-down.sh
    └── load-test.sh          # traffic to trigger the HPA
```

---

## Prerequisites

- Docker (Docker Desktop, OrbStack or Colima)
- `k3d`, `kubectl`, `helm`
- `argocd` CLI
- A Docker Hub account
- A GitHub repository with Actions enabled
- A Google Cloud project on the free trial, with IAM access for both developers
- `gcloud`, `terraform`, `ansible`
- A Tailscale account (free plan), shared with both developers
- Optional: `k6` or `hey` for load testing

---

## Order of work

The 19 branches in order, from first to last. In each step, **Aymen** and **Houda** work at the same time on their own branch. A step starts once the branches it depends on are merged into `main`.

Each branch has full instructions in [`tasks/`](tasks/README.md).

| Step | Aymen | Houda | Why this order |
|---|---|---|---|
| 1 | `chore/setup` *(together)* | `chore/setup` *(together)* | Repo, GCP project, Tailscale and conventions come before any code |
| 2 | `infra/cluster` | `infra/gcp-terraform` | Aymen builds the local cluster; Houda creates the GCP VM, which only needs the setup |
| 3 | `feat/billing` | `infra/argocd`, then `feat/inventory` | Argo CD needs the cluster; both services need the Kustomize layout from step 2 |
| 4 | `infra/gcp-ansible-k3s` | `infra/ci-build`, then `feat/gateway` | Ansible needs the VM and the Argo setup; CI and the gateway need billing and inventory |
| 5 | `infra/ci-gitops-bump` | `llm/ollama-prompts` | The tag bump needs the CI build; Ollama only needs Argo CD |
| 6 | `llm/ai-endpoint` | `obs/prometheus-platform` | The AI endpoint needs inventory, the CI bump and Ollama; Prometheus needs Argo and the gateway |
| 7 | `obs/loki-billing-argo` | Start the eval set in `llm/dashboard-eval` | Loki and billing monitoring plug into Houda's Prometheus stack |
| 8 | `perf/load-tuning` | Finish `llm/dashboard-eval` | Load tests need the GCP cluster, HPA and dashboards; the LLM dashboard needs Loki and the AI metrics |
| 9 | `llm/eval-ci` | Review Aymen's PRs, prepare `infra/hardening` | The CI eval needs Houda's eval script |
| 10 | Review Houda's PR | `infra/hardening` | The final review needs every service, the eval gate and the tuning done |
| 11 | `docs/final` | Review Aymen's PR | The docs describe the finished project |
| 12 | Record the demo *(together)* | Record the demo *(together)* | Everything is merged and running on GCP |

### Full sequence, one line per branch

1. `chore/setup` · **Aymen & Houda**
2. `infra/cluster` · **Aymen**
3. `infra/gcp-terraform` · **Houda**
4. `infra/argocd` · **Houda**
5. `feat/billing` · **Aymen**
6. `feat/inventory` · **Houda**
7. `infra/gcp-ansible-k3s` · **Aymen**
8. `infra/ci-build` · **Houda**
9. `feat/gateway` · **Houda**
10. `infra/ci-gitops-bump` · **Aymen**
11. `llm/ollama-prompts` · **Houda**
12. `llm/ai-endpoint` · **Aymen**
13. `obs/prometheus-platform` · **Houda**
14. `obs/loki-billing-argo` · **Aymen**
15. `llm/dashboard-eval` · **Houda**
16. `perf/load-tuning` · **Aymen**
17. `llm/eval-ci` · **Aymen**
18. `infra/hardening` · **Houda**
19. `docs/final` · **Aymen**

Then record the demo together.

### Rules
- **Merge early.** The other person may be waiting on your branch. Open the PR as soon as the "Done when" list is complete.
- **Review fast.** Review the other person's PR within a day, so no one is blocked.
- **If you're waiting**, review or pair on the other person's branch, or prepare the next one (read its task file, sketch the files), but don't merge out of order.

---

## Dashboards and alerts

### Dashboards
1. **Platform overview**: request rate, error rate and p95 latency per service (RED metrics).
2. **Kubernetes**: node and pod CPU and memory, restarts, HPA replica count.
3. **RabbitMQ**: queue depth, publish and consume rates, unacked messages.
4. **PostgreSQL**: connections, transactions, database size.
5. **Argo CD**: sync status, app health, deploy history.
6. **LLM**: see below.

### Alert rules (minimum)
| Alert | Condition |
|---|---|
| `GatewayHighErrorRate` | 5xx above 5% for 5 minutes |
| `BillingQueueBacklog` | `billing_queue` above 50 messages for 5 minutes |
| `PodCrashLooping` | Any pod restarted 3 or more times in 10 minutes |
| `LLMHighLatency` | LLM p95 latency above the threshold you set, for 10 minutes |
| `ArgoAppOutOfSync` | An Argo application out of sync for 15 minutes |

---

## LLMOps

The AI feature is treated like any other production service: versioned, monitored and tested before it ships.

### Metrics exported by the AI endpoint
| Metric | Type | Labels |
|---|---|---|
| `llm_requests_total` | counter | `model`, `prompt_version`, `status` |
| `llm_request_duration_seconds` | histogram | `model`, `prompt_version` |
| `llm_tokens_total` | counter | `model`, `prompt_version`, `direction` (input/output) |
| `llm_invalid_output_total` | counter | `prompt_version` (output that couldn't be parsed into a filter) |
| `llm_empty_result_total` | counter | `prompt_version` (valid filter, but no movie matched) |

### LLM dashboard
- Requests, latency and tokens over time, broken down by **prompt version**.
- Invalid-output rate per version.
- Annotations on each Argo CD deploy, so you can see a change land and what it did.

### Prompt workflow
1. Edit the prompt in `llmops/prompts/` and bump its version.
2. CI runs `llmops/eval/` against the test questions. The pipeline fails if accuracy drops below the threshold.
3. Merge to `main`, and Argo CD deploys the new ConfigMap.
4. Compare the old and new versions on the LLM dashboard.

---

## Resource budget

The local setup should run on a laptop with **8 GB of RAM**. The shared GCP VM (about 4 vCPU and 16 GB) has more room, but costs credit for every hour it runs.

- One k3d server and one agent.
- Argo CD core components only (no Dex, notifications or ApplicationSet unless needed).
- Prometheus retention set to 1–2 days, with low resource limits.
- Model of 1.5B parameters or smaller.
- No tracing (Tempo) in the base version.
- Bring the platform up in stages, in the same order as the [Order of work](#order-of-work).

---

## Definition of done

- [ ] `scripts/cluster-up.sh` builds everything from an empty machine, Argo CD included.
- [ ] `terraform apply` + the Ansible playbook build the shared GCP cluster from nothing, and Argo CD deploys `main` to it.
- [ ] Deleting a deployment by hand gets reverted by Argo CD automatically.
- [ ] A code change pushed to `main` reaches the cluster with no manual `kubectl` command.
- [ ] Stopping the Billing API fires an alert, and restarting it drains the queue with no lost orders.
- [ ] The load test makes the HPA scale up, and it shows on a Grafana dashboard.
- [ ] A prompt change is versioned, evaluated in CI, deployed and visible on the LLM dashboard.
- [ ] This README explains how to run, test and tear down the project.

---

## Bonus

- **Sealed Secrets** so encrypted secrets can live in Git.
- **Argo Rollouts**: canary release of a new prompt or model, sending 20% of traffic first.
- **Tempo + OpenTelemetry**: trace one request from the gateway through RabbitMQ to the Billing API.
- **Grafana alert to Discord or Slack**.

---

## Credits

Based on the **orchestrator** project from the Zone01 Cloud DevOps branch, originally built by Aymen Hiti ([@aymening](https://github.com/aymening)) and Houda Hdili ([@hdilihouda](https://github.com/hdilihouda)).