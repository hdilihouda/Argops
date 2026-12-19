# ArgOps

> A GitOps-managed microservices platform on Kubernetes, with full observability and an LLM feature run the LLMOps way.

ArgOps is a rebuild of the Zone01 **orchestrator** project (a movie inventory and billing system on K3s). It adds three things the original didn't have:

1. **GitOps with Argo CD**: Git is the single source of truth, and the cluster syncs itself to match.
2. **Observability with the Grafana stack**: metrics, logs, dashboards and alerts for every service.
3. **LLMOps**: an AI endpoint served by a local model, with versioned prompts and its own metrics and dashboard.

The goal is a project that shows the full path a real platform team owns: **code → CI → GitOps → Kubernetes → monitoring → AI in production**.

---

## Table of contents

- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Services](#services)
- [Requirements](#requirements)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Build plan](#build-plan)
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

## Tech stack

| Area | Tool |
|---|---|
| Cluster | K3s (run locally with **k3d**) |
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
│   │   └── overlays/local/
│   ├── llm/                  # ollama deployment, pvc, service
│   ├── monitoring/           # helm values, servicemonitors, alert rules, dashboards
│   └── argocd/
│       ├── root-app.yaml     # app-of-apps
│       └── apps/             # one Application per folder above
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
- Optional: `k6` or `hey` for load testing

---

## Build plan

Work in phases. Each phase should work before you start the next one.

| Phase | Goal | Done when |
|---|---|---|
| 1. Cluster | k3d cluster up with scripts | `kubectl get nodes` shows the server and agent nodes |
| 2. Argo CD | Argo CD installed, root app pointing at the repo | Argo UI shows the root app as Synced |
| 3. Apps | Orchestrator services deployed through Argo | All CRUD and billing tests pass through the gateway |
| 4. CI | Images built and tags bumped automatically | A push to `main` ends with the new version running in the cluster |
| 5. Monitoring | Prometheus, Grafana and Loki through Argo | All targets are UP, and logs are visible in Grafana |
| 6. Dashboards and alerts | Dashboards and rules as code | Stopping the Billing API fires the queue alert |
| 7. LLM | Ollama and the AI endpoint deployed | `/api/ai/ask` returns real movies from the DB |
| 8. LLMOps | LLM metrics, dashboard and CI eval | A prompt change shows up as a new version on the dashboard |
| 9. Demo | Load test and HPA scaling recorded | Grafana shows pods scaling up and back down |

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

The project should run on a laptop with **8 GB of RAM**.

- One k3d server and one agent.
- Argo CD core components only (no Dex, notifications or ApplicationSet unless needed).
- Prometheus retention set to 1–2 days, with low resource limits.
- Model of 1.5B parameters or smaller.
- No tracing (Tempo) in the base version.
- Bring the platform up in stages, in the same order as the build plan.

---

## Definition of done

- [ ] `scripts/cluster-up.sh` builds everything from an empty machine, Argo CD included.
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
- **Deploy to a cloud VM** with the same Git repo, to show the setup isn't tied to a laptop.

---

## Credits

Based on the **orchestrator** project from the Zone01 Cloud DevOps branch, originally built by Aymen Hiti ([@aymening](https://github.com/aymening)) and Houda Hdili ([@hdilihouda](https://github.com/hdilihouda)).
