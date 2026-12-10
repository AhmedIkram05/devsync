# DevSync

> I built DevSync as a team task tracker with role-based boards for developers, team leads and admins, realtime project rooms with comments and presence, and GitHub OAuth linking to issues and PRs with comment write-back. I ran the full stack on GKE Standard in September 2026 and kept dated receipts from that run. In December 2026 I ran **757** backend unit tests successfully (`uv run --no-sync pytest tests/unit -q` in `backend/`, 3.38s), collected **930** backend tests in total (173 integration tests collected; execution needs Postgres locally, and CI runs them against its Postgres service), ran **80** Jest suites with **1020** tests successfully, and counted **17** Cypress cases across 6 specs (execution happens in the CI e2e-tests job against the served build), and the committed CI k6 baseline captured on 2026-10-26 recorded p95 **41.51ms** at **43.19** requests per second with error rate 0. The September 2026 live receipt was **250/250** checks at 3 VU over 30s, p95 232ms and p99 447ms. I wrote this README as a three-minute skim for a reviewer: the evidence is dated and scoped below, and the longer reasoning is linked below.
>
> - Role-based workspaces for developer, team lead and admin, with self-registration settings controlled by an admin.
> - Realtime project rooms with comments and presence, where membership is re-checked on every emit.
> - GitHub OAuth sign-in, issue and PR linking, and comment write-back to GitHub. Write-back is one direction only; issues and PRs are not kept in bidirectional sync.
> - Task boards with assignments, deadlines and progress, plus Reports with per-developer completion and admin user management and retention settings.

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&labelColor=000000&logo=python" alt="Python"></a>
  <a href="https://flask.palletsprojects.com/"><img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&labelColor=000000&logo=flask" alt="Flask"></a>
  <a href="https://socket.io/"><img src="https://img.shields.io/badge/Flask_SocketIO-010101?style=for-the-badge&labelColor=000000&logo=socketdotio" alt="Flask-SocketIO"></a>
  <a href="https://www.sqlalchemy.org/"><img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&labelColor=000000&logo=sqlalchemy" alt="SQLAlchemy"></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&labelColor=000000&logo=postgresql" alt="PostgreSQL"></a>
  <a href="https://redis.io/"><img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&labelColor=000000&logo=redis" alt="Redis"></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&labelColor=000000&logo=react" alt="React"></a>
  <a href="https://vite.dev/"><img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&labelColor=000000&logo=vite" alt="Vite"></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&labelColor=000000&logo=tailwindcss" alt="Tailwind CSS"></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&labelColor=000000&logo=docker" alt="Docker"></a>
  <a href="https://kubernetes.io/"><img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&labelColor=000000&logo=kubernetes" alt="Kubernetes"></a>
  <a href="https://cloud.google.com/"><img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&labelColor=000000&logo=googlecloud" alt="Google Cloud"></a>
  <a href="https://www.terraform.io/"><img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&labelColor=000000&logo=terraform" alt="Terraform"></a>
  <a href="https://github.com/features/actions"><img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&labelColor=000000&logo=githubactions" alt="GitHub Actions"></a>
  <a href="https://nginx.org/"><img src="https://img.shields.io/badge/nginx-009639?style=for-the-badge&labelColor=000000&logo=nginx" alt="nginx"></a>
  <a href="https://jestjs.io/"><img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&labelColor=000000&logo=jest" alt="Jest"></a>
  <a href="https://www.cypress.io/"><img src="https://img.shields.io/badge/Cypress-17202C?style=for-the-badge&labelColor=000000&logo=cypress" alt="Cypress"></a>
  <a href="https://docs.pytest.org/"><img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&labelColor=000000&logo=pytest" alt="Pytest"></a>
  <a href="https://k6.io/"><img src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&labelColor=000000&logo=k6" alt="k6"></a>
</p>

<p align="center">
  <a href="https://github.com/AhmedIkram05/devsync/actions/workflows/ci.yml"><img src="https://github.com/AhmedIkram05/devsync/actions/workflows/ci.yml/badge.svg" alt="CI"/></a>
  <a href="https://github.com/AhmedIkram05/devsync/actions/workflows/k8s-cd.yml"><img src="https://github.com/AhmedIkram05/devsync/actions/workflows/k8s-cd.yml/badge.svg" alt="K8s CD"/></a>
  <a href="https://github.com/AhmedIkram05/devsync/actions/workflows/k8s-pr.yml"><img src="https://github.com/AhmedIkram05/devsync/actions/workflows/k8s-pr.yml/badge.svg" alt="K8s PR"/></a>
  <a href="https://github.com/AhmedIkram05/devsync/actions/workflows/codeql.yml"><img src="https://github.com/AhmedIkram05/devsync/actions/workflows/codeql.yml/badge.svg" alt="CodeQL"/></a>
  <a href="https://github.com/AhmedIkram05/devsync/actions/workflows/security-weekly.yml"><img src="https://github.com/AhmedIkram05/devsync/actions/workflows/security-weekly.yml/badge.svg" alt="Security Weekly"/></a>
  <a href="https://codecov.io/gh/AhmedIkram05/DevSync"><img src="https://codecov.io/gh/AhmedIkram05/DevSync/branch/main/graph/badge.svg" alt="Codecov"/></a>
</p>

<p align="center">
  <img src="docs/assets/gke-carousel.gif" width="600" alt="GKE prod cluster and workloads tour"/>
  <br/><em>Cluster list captured Sep 2026; workloads slide updated Dec 2026: 8 workloads including the devsync-maintenance CronJob, with backend and frontend 2/2 Running.</em>
</p>

> Status: DevSync ran on GKE Standard in Sep 2026, and the receipts, runs and captures in this README are dated to that period. At the Dec 2026 audit, DNS for gcp.devsyncapp.me resolved but HTTPS returned 000, so the deployment was not reachable then. Deploys are gated off unless the repository variable GKE_DEPLOY_ENABLED is set to true. The recorded running cost in Sep 2026 was about $4-5/day while the environment stood. Treat every number below by its date and scope, and re-run the tests or read the committed baseline if you need current figures.

<details>
<summary>Contents</summary>

- [Architecture Overview](#architecture-overview)
- [Every Piece in One Line](#every-piece-in-one-line)
- [Why It's Interesting](#why-its-interesting)
- [Key Metrics](#key-metrics)
- [Demos](#demos)
  - [Monitoring (Sep 2026)](#monitoring-sep-2026)
  - [Test suites (Dec 2026)](#test-suites-dec-2026)
  - [Pipelines (Sep 2026 receipts)](#pipelines-sep-2026-receipts)
  - [Developer workspace](#developer-workspace)
  - [Team lead workspace](#team-lead-workspace)
  - [Admin workspace](#admin-workspace)
  - [GCP platform infrastructure](#gcp-platform-infrastructure)
  - [Load test evidence](#load-test-evidence)
- [Trade-offs That Mattered](#trade-offs-that-mattered)
- [Deep Dives](#deep-dives)
- [Testing](#testing)
- [Infrastructure](#infrastructure)
- [CI/CD Pipeline](#cicd-pipeline)
- [Security Model](#security-model)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Documentation](#documentation)
- [Related Projects](#related-projects)
- [About Ahmed Ikram](#about-ahmed-ikram)

</details>

## Architecture Overview

A browser reaches the GCE Ingress over managed TLS. The prod overlay pins three hosts, devsyncapp.me, <www.devsyncapp.me> and gcp.devsyncapp.me, to one managed certificate. nginx serves the React SPA and proxies /api and /socket.io calls to the Flask backend on Gunicorn with gevent workers. The backend holds project rooms over Socket.IO, uses Redis as the message queue, presence store, rate-limit counter store and JWT blocklist store, and writes application state to PostgreSQL. In the prod overlay that database is Cloud SQL devsync-db on Postgres 16 with a private IP; in local Compose and in dev/PR environments the database is an in-cluster Postgres 16 container. A migrate Job runs before rollout, and a maintenance CronJob runs nightly retention cleanup.

```mermaid
flowchart TB
    USER["Browser"]
    ING["GCE Ingress + managed TLS<br/>3 hosts in prod overlay"]
    FE["nginx frontend<br/>React SPA, 2 replicas"]
    BE["Flask backend + Socket.IO<br/>Gunicorn gevent, 2 workers per pod"]
    REDIS[("Redis, single replica<br/>message queue, presence, limiter, blocklist")]
    SQL[("Cloud SQL Postgres 16<br/>devsync-db, private IP")]
    PGDEV[("Postgres 16<br/>local Compose and dev/PR")]
    GH["GitHub OAuth and API"]
    JOB["Migrate Job"]
    CRON["Maintenance CronJob<br/>nightly retention cleanup"]

    USER --> ING
    ING --> FE
    FE --> BE
    BE --> REDIS
    BE --> SQL
    BE -.-> PGDEV
    BE <--> GH
    JOB --> SQL
    CRON --> SQL
```

Socket.IO uses at-most-once emit with a database as the source of truth for notifications. The client deduplicates by notification id and refetches over REST after a reconnect. There are no sequence ids and no replay. Membership is re-checked on every emit, and fan-out originates on the pod that holds the room before the Redis message queue carries it to other pods. Presence keys of the form presence:user:<id> are written with a 30s TTL. There is no presence-query reader; the only read is the delete-guard value check in _presence_delete, so no live presence surface consumes them yet in the current code. Secrets follow a split worth stating plainly: Terraform manages six Secret Manager secret containers, and External Secrets Operator syncs seven keys into the namespace every 5m, adding SECRET_KEY, which is bootstrap-only in Terraform terms. Nine NetworkPolicy objects are declared and are not enforced because the cluster has no Dataplane V2. Binary Authorization is set to DRYRUN_AUDIT_LOG_ONLY; the blocking supply-chain gate in the CD workflow is cosign and SLSA verification. The detailed receipts behind the September 2026 build are in [docs/planning/k8s-prod-platform.md](docs/planning/k8s-prod-platform.md) and [docs/planning/k8s-phase2-scaling.md](docs/planning/k8s-phase2-scaling.md), and both carry status headers marking them as historical records of that period.

## Every Piece in One Line

| Piece | What it does |
| --- | --- |
| GKE Standard cluster devsync-prod | Zonal us-central1-a, REGULAR channel, e2-medium node pool autoscaling 2-6 |
| Terraform | Root configuration plus gke and iam modules; google provider lock 8.11.0, helm provider 3.3.0, Terraform 1.5.0 or later; WIF OIDC for this repository; private services access range 10.50.40.0/24 in cloudsql.tf |
| GCE Ingress and certificate | Prod overlay pins devsyncapp.me, <www.devsyncapp.me> and gcp.devsyncapp.me, one managed certificate for the three domains, Cloud Armor rate-based ban after 1000 requests in 60s from one IP for 600s, and no WAF rules |
| Frontend deployment | nginx 1.31.8-alpine serving the Vite-built SPA, 2 replicas, HPA 2-6 at CPU 60, PodDisruptionBudget maxUnavailable 1 |
| Backend deployment | Flask-SocketIO on Gunicorn gevent, 2 of 2 replicas in the Sep 2026 capture, GUNICORN_WORKERS=2 in the Kubernetes ConfigMap against a code default of 1, HPA 2-4 at CPU 60, PodDisruptionBudget maxUnavailable 1 |
| Probes and jobs | Startup and liveness probes on /health, readiness probe on /readyz, a migrate Job before rollout, and a maintenance CronJob on schedule 0 3 ** * for retention cleanup |
| Redis and realtime | Single in-cluster Redis used as Socket.IO message queue, presence store, rate-limit store and blocklist store; presence keys presence:user:<id> SETEX 30s are written with no presence-query reader (the only read is the delete-guard value check in _presence_delete) |
| Socket delivery | At-most-once emit, database-authoritative notifications, client deduplication by notification id, REST refetch on reconnect, no sequence ids or replay, membership re-checked on every emit |
| Data tier | Prod shape is the managed-db overlay on Cloud SQL devsync-db, POSTGRES_16, db-g1-small, 10GB, private IP; in-cluster Postgres 16 is the local Compose and dev/PR shape |
| Secrets | Terraform manages 6 Secret Manager containers; External Secrets Operator syncs 7 keys every 5m, adding SECRET_KEY which is bootstrap-only in Terraform terms |
| NetworkPolicy and Binary Authorization | 9 NetworkPolicy objects declared and not enforced without Dataplane V2; Binary Authorization DRYRUN_AUDIT_LOG_ONLY, with cosign and SLSA verification as the blocking gate in k8s-cd |
| CI and CD workflows | Five workflow files cover CI, Kubernetes CD, Kubernetes PR previews, CodeQL and a weekly security report; cloud work in k8s-cd and k8s-pr is gated on the repository variable GKE_DEPLOY_ENABLED=true |
| Observability | GCP dashboard and alerts built in Terraform, with log-backed checks for backend restarts, Redis degradation and Cloud SQL disk usage, evidenced in the Sep 2026 monitoring capture below |
| Local development | Docker Compose runs 4 services: frontend, backend, postgres and redis |

## Why It's Interesting

I would point a reviewer at these parts first, because each one is a decision I had to evidence rather than assert. The linked sections in docs/deep-dives.md carry the longer reasoning.

| Decision | Why a reviewer should care | Detail |
| --- | --- | --- |
| One Redis message queue line turns pod-local rooms into cluster-wide rooms | A single configuration value changed the scaling story, and a standing cross-pod receipt test proves delivery between pods | [Backend Architecture](docs/deep-dives.md#backend-architecture) |
| Membership is re-checked on every emit | Room isolation holds by construction on each send path, and the September 2026 run exercised polling, websocket and port-forward delivery | [Backend Architecture](docs/deep-dives.md#backend-architecture) |
| One Redis counter shares the rate limit across replicas | The 300 requests per 60s budget is per client, per endpoint and shared across pods, with a fail-open path on Redis error and fail-closed credential routes | [Security Model](docs/deep-dives.md#security-model) |
| Images are digest-pinned with sign-off in CD | Stored-key cosign signatures and SLSA provenance are verified inside k8s-cd before rollout, while Binary Authorization stays in audit-only mode | [CI/CD Pipeline](docs/deep-dives.md#cicd-pipeline) |
| Database choice differs by environment on purpose | Prod uses managed Cloud SQL over a private IP, while local and PR setups use in-cluster Postgres 16, and the overlay switch is explicit | [Database Design](docs/deep-dives.md#database-design) |
| Load claims are separated into a committed baseline and a dated live receipt | The CI baseline guards regressions on every relevant change, and the September 2026 live run is kept as a receipt with its own limits stated | [Load Testing (k6)](docs/deep-dives.md#load-testing-k6) |
| Test evidence is dated and scoped | The December 2026 figures state what ran locally, what was collected and counted, and what CI executes, with the command behind each figure | [Testing Strategy](docs/deep-dives.md#testing-strategy) |

## Key Metrics

Every figure below carries a date, a scope and a method. If a number has no date next to it, treat it as configuration rather than a measurement.

| Metric | Value | Date and scope | Method |
| --- | --- | --- | --- |
| Backend unit tests | **757** passed | Dec 2026, backend unit suite, run locally in 3.38s | `uv run --no-sync pytest tests/unit -q` in `backend/` |
| Backend tests collected | **930** collected: **757** unit plus **173** integration, including 2 cross-pod receipt tests; integration tests collected in Dec 2026 and executed by CI against its Postgres service | Dec 2026, backend suite | `uv run pytest --collect-only` |
| Frontend unit tests | **80** Jest suites, **1020** tests passed | Dec 2026, frontend suite, run locally | Jest run, Dec 2026 |
| End-to-end tests | **17** Cypress cases across **6** specs counted in Dec 2026; execution happens in the CI e2e-tests job against the served build | Dec 2026 count, frontend e2e suite | Cypress spec and case count |
| Backend coverage gate | **80** as --cov-fail-under=80, scope backend/src, unit suite only | On pull requests and on main | pytest coverage configuration in CI |
| Frontend coverage gates | branches **75**; functions, lines and statements **85** | On pull requests and on main | Jest coverage thresholds in CI |
| CI k6 baseline | p95 **41.51ms**, p99 **87.25ms**, **43.19** rps, error rate **0** | Captured 2026-10-26, committed baseline | backend/tests/perf/baseline.json |
| k6 tripwires against the baseline | **3x** baseline p95, **4x** baseline p99, +5pp error rate, -30% rps | CI gate, current configuration | Committed baseline comparison |
| Historical live k6 receipt | **250/250** checks, p95 **232ms**, p99 **447ms**, 3 VU over 30s | 2026-09-12, against the then-running deployment | Live k6 run record from the Sep 2026 build |
| Live load limit observed | 10 VU was never green; requests returned 429 at the live limiter | Sep 2026 live run | Recorded production behaviour of the 300/60s limiter |
| JWT session lifetimes | access token **15** minutes; refresh token **7** days; HTTP cookies only for browser auth | Current code, Dec 2026 audit | Authentication code and cookie configuration |
| Global rate limit | **300** requests per **60**s per client per endpoint, fail-open on Redis error | Current code; RATE_LIMIT_REQUESTS_PER_WINDOW=0 disables it for CI perf runs only | Limiter configuration |
| Credential route limits | **5** per 60s on auth credential routes, refresh **10** per 60s, token **5** per 60s, fail-closed | Current code, Dec 2026 audit | Limiter configuration for auth routes |
| Recorded running cost | about **$4-5** per day while standing | Sep 2026 only | Recorded while the environment stood; not a current price |

The September 2026 live k6 receipt and the October 2026 CI baseline measure different systems and should not be averaged. The live run exercised the deployed ingress, limiter and database path at 3 VU. The baseline is a localhost CI gate with the limiter disabled. The 10 VU live attempt failed with 429 responses from the limiter, which is the configured behaviour at that traffic level rather than a defect in the run.

## Demos

The media below is the September 2026 capture set unless a caption says otherwise. File paths are unchanged from the previous README so existing links and history stay intact.

### Monitoring (Sep 2026)

<p align="center">
  <img src="docs/assets/monitoring-carousel.gif" width="600" alt="Monitoring tour"/>
  <br/><em>Sep 2026 capture: dashboard CPU and restart tiles, BackendDown log evidence, error logs, and the firing-alert list from the standing environment at that time.</em>
</p>

### Test suites (Dec 2026)

<p align="center">
  <img src="docs/assets/tests-carousel.gif" width="600" alt="Test suites tour"/>
  <br/><em>Dec 2026: backend unit 757 passed (`uv run --no-sync pytest tests/unit -q` in `backend/`, 3.38s); backend integration 173 collected (930 backend total), executed by CI against its Postgres service; Jest 80 suites and 1020 tests passed; Cypress 17 cases across 6 specs counted, with execution in the CI e2e-tests job against the served build. Regenerated Dec 2026 from the same terminal cards shown below it.</em>
</p>

### Pipelines (Sep 2026 receipts)

<p align="center">
  <img src="docs/assets/workflows-carousel.gif" width="600" alt="Pipeline tour"/>
  <br/><em>Sep 2026 receipts, shown as historical runs rather than current status: CI run 166, K8s CD run 32 and K8s PR run 30.</em>
</p>

### Developer workspace

<p align="center">
  <img src="docs/assets/dev.gif" width="600" alt="Developer dashboard demo"/>
  <br/><em>Sep 2026 capture. The browser frame shows the old www.devsyncapp.me domain from that period. Boards, GitHub linking and realtime comments are visible in the recording.</em>
</p>

### Team lead workspace

<p align="center">
  <img src="docs/assets/tl.gif" width="600" alt="Team lead dashboard demo"/>
  <br/><em>Sep 2026 capture. The browser frame shows the old www.devsyncapp.me domain from that period. Reports and team assignments are visible in the recording.</em>
</p>

### Admin workspace

<p align="center">
  <img src="docs/assets/admin.gif" width="600" alt="Admin dashboard demo"/>
  <br/><em>Sep 2026 capture. The browser frame shows the old www.devsyncapp.me domain from that period. User management and system settings are visible in the recording.</em>
</p>

### GCP platform infrastructure

<p align="center">
  <img src="docs/assets/gcp-infra-carousel.gif" width="600" alt="GCP infra tour"/>
  <br/><em>Sep 2026 capture of the GCP estate as it stood then: node pool, managed Postgres and synced secrets, recorded for the September 2026 build.</em>
</p>

### Load test evidence

<p align="center">
  <img src="docs/assets/images/k6-load-test.png" width="600" alt="k6 committed baseline results"/>
  <br/><em>Committed baseline card (captured 2026-10-26, `backend/tests/perf/baseline.json`): p95 41.51ms, p99 87.25ms, 43.19 rps, error rate 0, with in-script thresholds p95 under 500ms and p99 under 1000ms. Separate historical live receipt (2026-09-12): 250/250 checks at 3 VU over 30s, p95 232ms, p99 447ms.</em>
</p>

## Trade-offs That Mattered

| Decision | Alternative considered | Why |
| --- | --- | --- |
| Stored-key cosign signing in CD | Keyless OIDC signing | Keyless signing hung in this setup and the bundle path failed; a stored key with custom attestation produced verifiable signatures in the pipeline |
| GKE Standard in one zone, us-central1-a | Regional cluster | The zonal cluster had proven node capacity for an e2-medium pool autoscaling 2-6, and a regional layout would have added cost I could not justify for one user of the system |
| Single in-cluster Redis | Managed Redis service | Message transit and TTL state rebuild on restart, and a standing managed bill for a personal project was hard to defend |
| Cloud SQL over a private IP with no proxy | Public IP or an Auth Proxy sidecar | Private IP with sslmode require is the simplest correct shape here; a proxy earns its place only if private IP stops working or IAM database authentication is adopted |
| Global limiter fails open on Redis error, with a credential-route exception | Fail closed everywhere | A cache outage should not become an application outage. Auth credential routes, refresh and token endpoints are the exception and fail closed at 5 per 60s, 10 per 60s and 5 per 60s |
| JWT blocklist fails open on Redis error, with a refresh-reuse exception | Fail closed everywhere | A blocklist read error is logged and the request is allowed; reuse of a known-revoked refresh token fails closed and revokes the session. A cached socket token exception disconnects the socket |
| Vite migration, completed | Staying on the previous bundler setup | The migration is done: Vite 8.3.8 builds the SPA, the nginx image serves the built output, and Jest and Cypress run against the Vite configuration |
| Prod hostname pinned in the ingress overlay | Catch-all host routing | Pinning the rule to the three prod hosts stops unrelated domains pointed at the load balancer from routing into the application |

## Deep Dives

The long-form reference lives in [docs/deep-dives.md](docs/deep-dives.md), covering backend and frontend architecture, the database design, testing, k6 methodology, security, observability, Terraform and CI/CD. This README keeps the one-line version of each piece and the dated evidence, and links out for depth. Architectural decisions are recorded as ADRs in [docs/planning/adr/](docs/planning/adr/). The planning documents under docs/planning/ carry status banners or headers; several are historical records of the September 2026 build, so check the header date before treating any statement there as current.

## Testing

In December 2026 the backend unit suite ran locally with 757 tests passed (`uv run --no-sync pytest tests/unit -q` in `backend/`, 3.38s). Collection with `uv run pytest --collect-only` gave 930 backend tests in total: 757 unit and 173 integration, including 2 cross-pod receipt tests. The integration tests were collected in December 2026; execution needs Postgres locally, and CI runs them against its Postgres service. The Jest run in December 2026 passed 1020 tests across 80 suites. The Cypress suite was counted in December 2026 at 17 cases across 6 specs; the CI e2e-tests job executes those cases against the served build.

Coverage gates run on pull requests and on main. The backend gate applies --cov-fail-under=80 to the unit suite with scope backend/src. The frontend gates require branches at 75 and functions, lines and statements at 85. The k6 CI gate compares against backend/tests/perf/baseline.json, captured 2026-10-26, and trips at 3x baseline p95, 4x baseline p99, a 5 percentage point rise in error rate, or a 30% fall in requests per second. Local commands are listed under Getting Started.

## Infrastructure

The Kubernetes target is GKE Standard, zonal in us-central1-a, REGULAR channel, with an e2-medium node pool autoscaling from 2 to 6 nodes. Kubernetes manifests live under k8s/base with overlays under k8s/overlays, including the prod overlay that pins the three ingress hosts and the managed-db overlay that switches the backend to Cloud SQL. The backend runs 2 replicas on Gunicorn with gevent and GUNICORN_WORKERS=2 from the ConfigMap, against a code default of 1, with an HPA from 2 to 4 at CPU 60. The frontend runs 2 replicas behind an HPA from 2 to 6 at CPU 60. Both tiers carry PodDisruptionBudgets with maxUnavailable 1. Startup and liveness probes use /health and the readiness probe uses /readyz. A migrate Job runs on rollout and the maintenance CronJob runs retention cleanup nightly.

Terraform, at version 1.5.0 or later with the google provider locked at 8.11.0 and helm at 3.3.0, manages the cluster, identity plumbing, Artifact Registry, Cloud SQL, Cloud Armor, the monitoring dashboard and alerts. The managed database devsync-db runs POSTGRES_16 on db-g1-small with 10GB of storage over a private IP, with the private services access range at 10.50.40.0/24. Local Compose and PR preview environments use in-cluster Postgres 16 instead. Two version points are worth knowing because the skew is real: CI uses Python 3.11 while the backend Docker image is python:3.15.0-slim-bookworm, and the frontend build image is node 26.13.1-alpine while CI uses node 22. I kept both facts visible rather than aligning them on paper, because the images actually built and shipped were the Docker ones.

Cloud Armor sits in front of the ingress with a rate-based ban: an IP exceeding 1000 requests in 60s is banned for 600s. There are no WAF rules. Secrets are split across two systems. Terraform manages 6 Secret Manager containers. External Secrets Operator then syncs 7 keys into the application namespace every 5 minutes, adding SECRET_KEY to the six managed keys from the Terraform point of view, where SECRET_KEY is bootstrap-only. Nine NetworkPolicy objects are declared in the manifests and are not enforced, because the cluster does not run Dataplane V2, so pod network restrictions should not be claimed for the September 2026 estate. Binary Authorization evaluates in DRYRUN_AUDIT_LOG_ONLY mode. The gate that actually blocks a bad image is cosign and SLSA verification inside the k8s-cd workflow.

## CI/CD Pipeline

Five workflow files live in .github/workflows. ci.yml runs 11 jobs across 632 lines, path-filtered where appropriate, with the Kubernetes validation job running on every event. k8s-cd.yml runs 10 jobs across 755 lines, including a deploy-switch step, and covers build, Trivy scanning at HIGH and CRITICAL, stored-key cosign signing, Syft SBOM generation, SLSA provenance, Terraform plan and apply, the managed-db rollout with its digest tripwire and migrate wait, and post-deploy verification. k8s-pr.yml runs 7 jobs across 446 lines and provisions ephemeral pr-<n> namespaces with a sticky comment and garbage collection on close. codeql.yml, at 53 lines, runs CodeQL analysis. security-weekly.yml, at 69 lines, produces a weekly security report and is report-only, ending each job with continue-on-error so findings do not block unrelated work.

All cloud work in k8s-cd.yml and k8s-pr.yml is gated on the repository variable GKE_DEPLOY_ENABLED being set to true. With the variable unset or false, those workflows do not deploy. This is deliberate: the code remains deployable, and re-enabling deploys is a one-variable change rather than a code change.

## Security Model

Browser authentication uses JWT access tokens lasting 15 minutes and refresh tokens lasting 7 days, carried in HTTP cookies only. Socket.IO additionally accepts bearer tokens for non-browser clients. A cached socket token exception disconnects the socket rather than allowing the connection to continue. The JWT blocklist fails open on a Redis error: the error is logged and the request proceeds. Two exceptions matter. Reuse of a known-revoked refresh token jti fails closed, and the refresh path revokes the session. Socket connections with a cached-token exception are disconnected.

Rate limiting has two shapes. The global limiter allows 300 requests per 60s per client per endpoint, stored in Redis, and fails open on a Redis error so that a cache outage does not take the product down. Setting RATE_LIMIT_REQUESTS_PER_WINDOW to 0 disables all limits, and that setting is used for CI performance runs only. Credential routes are stricter and fail closed: auth credential routes allow 5 requests per 60s, the refresh endpoint allows 10 per 60s, and the token endpoint allows 5 per 60s.

At the network edge, Cloud Armor bans an IP for 600s after more than 1000 requests in 60s, and there are no WAF rules. Secrets reach pods through the split described under Infrastructure: 6 Terraform-managed Secret Manager containers, 7 keys synced by External Secrets Operator every 5 minutes. Declared NetworkPolicy objects are not enforced without Dataplane V2, and Binary Authorization runs in audit-only mode, so neither should be presented as an active control. The blocking control in the delivery path is cosign signature and SLSA provenance verification inside k8s-cd, on digest-pinned images. Role checks for developer, team lead and admin are applied in the backend, and Socket.IO room membership is re-checked on every emit.

## Getting Started

### Prerequisites

- Docker with Docker Compose, for the local stack.
- Python 3.11 or later and Node 20 or later, for running tests on the host.
- gcloud and Terraform 1.5.0 or later, only if you intend to work on the GCP deployment.

### Run it

```bash
git clone https://github.com/AhmedIkram05/DevSync
cd DevSync
cp .env.example .env
# At minimum, generate JWT_SECRET_KEY:
#   python3 -c "import secrets; print(secrets.token_hex(32))"

make up
```

`make up` starts the 4 Compose services: frontend, backend, postgres and redis. Open <http://localhost:3000>. The frontend nginx proxies /api and /socket.io requests to the backend.

Port note: Compose publishes the frontend on DEVSYNC_FRONTEND_PORT, default 3000, and the database port through DEVSYNC_POSTGRES_PORT. Both are compose-level settings rather than application settings, as flagged in the configuration table. If port 3000 is taken on your machine, run `DEVSYNC_FRONTEND_PORT=3001 make up` and open <http://localhost:3001>.

### Troubleshooting

- Port 3000 already in use: set DEVSYNC_FRONTEND_PORT to a free port before `make up`.
- Backend logs: `docker compose logs -f backend`.
- Missing JWT secret: generate JWT_SECRET_KEY as shown above and restart the backend service.
- Database connection errors on first boot: wait for `make up` to finish (it already passes `--wait` to Compose), then check `docker compose ps`.

### Configuration

The table lists variables the application itself reads. Defaults are shown only where the code or the deployment defines one.

| Variable | Purpose | Default |
| --- | --- | --- |
| DATABASE_URL | PostgreSQL connection string | Supplied by the environment |
| JWT_SECRET_KEY | JWT signing key for access and refresh tokens | Required; generate one |
| SECRET_KEY | Flask secret key, optional | Optional |
| FERNET_KEY | Fernet key used to encrypt stored GitHub OAuth tokens | Supplied by the environment |
| FERNET_KEYS | Additional Fernet keys, for key rotation | Supplied by the environment |
| FRONTEND_URL | Frontend origin used for CORS and socket checks | Supplied by the environment |
| CORS_ALLOWED_ORIGINS | Additional allowed CORS origins | Supplied by the environment |
| REDIS_URL | Redis used for the socket message queue, presence, limiter and blocklist | Supplied by the environment |
| GITHUB_CLIENT_ID | GitHub OAuth client id | Supplied by the environment |
| GITHUB_CLIENT_SECRET | GitHub OAuth client secret | Supplied by the environment |
| RATE_LIMIT_REQUESTS_PER_WINDOW | Global rate-limit budget per window; 0 disables all limits and is for CI perf runs only | 300 |
| RATE_LIMIT_WINDOW_SECONDS | Rate-limit window length in seconds | 60 |
| JWT_COOKIE_SECURE | Restricts auth cookies to HTTPS when true | Supplied by the environment |
| JWT_COOKIE_SAMESITE | SameSite attribute on auth cookies | Supplied by the environment |
| GUNICORN_WORKERS | Gunicorn worker count in the backend image | Code default 1; the Kubernetes ConfigMap sets 2 |
| MIGRATE_ON_BOOT | Runs database migrations when the backend boots | Supplied by the environment |
| DB_BOOTSTRAP_FALLBACK | Fallback behaviour when database bootstrap checks fail | Supplied by the environment |
| DB_POOL_SIZE, DB_MAX_OVERFLOW, DB_POOL_TIMEOUT, DB_POOL_RECYCLE | SQLAlchemy connection pool sizing and recycling | Supplied by the environment |

Four variables appear in Compose and infrastructure files and are not read by the application code: FLASK_APP, POSTGRES_PASSWORD, DEVSYNC_FRONTEND_PORT and DEVSYNC_POSTGRES_PORT. They are listed here so nobody configures the app through them by mistake.

### Tests

```bash
# Backend unit: 757 passed in Dec 2026 (uv run --no-sync pytest tests/unit -q in backend/, 3.38s)
uv run pytest backend/tests/unit -q
# Backend integration: 173 collected in Dec 2026 (930 backend total, including 2 cross-pod);
# execution needs Postgres locally, and CI runs it against its Postgres service
uv run pytest backend/tests/integration -q

# Frontend: Jest 80 suites / 1020 tests passed in Dec 2026
npm test --prefix frontend

# E2E: 17 Cypress cases across 6 specs, counted in Dec 2026; execution happens in the
# CI e2e-tests job against the served build. Start the stack first (make up), then:
cd frontend && npx cypress run
```

### Deploy

Production deploys run through k8s-cd.yml on push to main: build to Artifact Registry, sign and attest, Terraform apply, managed-db rollout with the migrate Job, verification, then artifact collection. As noted in the status box, cloud work in k8s-cd.yml and k8s-pr.yml runs only when the repository variable GKE_DEPLOY_ENABLED is true. k8s-pr.yml creates an ephemeral pr-<n> namespace per pull request and removes it on close.

## Documentation

| Document | Status |
| --- | --- |
| [docs/deep-dives.md](docs/deep-dives.md) | Current long-form reference for architecture, realtime, database, testing, k6, security, Terraform and CI/CD |
| [docs/backend/swagger.yaml](docs/backend/swagger.yaml) | API reference for the /api/v1 routes |
| [docs/backend/api-conventions.md](docs/backend/api-conventions.md) | Error and response contract, status codes and rate limits |
| [docs/backend/rbac.md](docs/backend/rbac.md) | Role and permission matrix for developer, team lead and admin |
| [docs/backend/models.md](docs/backend/models.md) | Entity descriptions for the database tables |
| [docs/backend/load-testing.md](docs/backend/load-testing.md) | k6 gate, thresholds, baseline and local runbook |
| [docs/backend/query-performance.md](docs/backend/query-performance.md) | Query performance notes |
| [docs/planning/k8s-prod-platform.md](docs/planning/k8s-prod-platform.md) | Historical record: as-built v1.10 status header dated Sep 2026, kept as the receipt for the first prod build |
| [docs/planning/k8s-phase2-scaling.md](docs/planning/k8s-phase2-scaling.md) | Historical record: v3.0 status header dated 2026-09-13, covering the permanent hardening work |
| [docs/planning/k8s.md](docs/planning/k8s.md) | Thin pointer to the two planning documents above, with standing-environment notes from Sep 2026 |
| [docs/planning/CONTEXT.md](docs/planning/CONTEXT.md) | Glossary of project terms |
| [docs/planning/adr/](docs/planning/adr/) | ADRs 0001 to 0004, recorded decisions with status lines |
| [docs/audit-2026-10-09.md](docs/audit-2026-10-09.md) | Dated audit from Oct 2026 |
| [docs/Design.pdf](docs/Design.pdf) | Original architecture design document, historical |

## Related Projects

- [WikiStream](https://github.com/AhmedIkram05/WikiStream): realtime Wikipedia streaming analytics with an async SSE consumer, ClickHouse, a BigQuery warehouse and Terraform on Google Cloud.
- [SWE-Qwen](https://github.com/AhmedIkram05/SWE-Qwen): SWE-bench to QLoRA fine-tuning to execution-based evaluation, an LLMOps platform.
- [LAAD](https://github.com/AhmedIkram05/laad): ATM log aggregation and diagnostics with Kafka streaming, three-layer ML anomaly detection and an agentic RAG assistant.
- [StockLens](https://github.com/AhmedIkram05/StockLens): FinTech mobile app with OCR receipt scanning, portfolio analytics, an LSTM forecaster and a self-built MCP server.
- [W3C ETL Pipeline](https://github.com/AhmedIkram05/W3C-ETL-Pipeline): serverless Azure ETL from W3C web logs through Databricks DLT to dbt to Power BI.

## About Ahmed Ikram

I designed and built DevSync end to end: the Flask and SQLAlchemy backend, JWT auth with cookie sessions, cross-pod Socket.IO rooms, the React frontend, the Terraform estate and the GitHub Actions pipelines that ship it. I built it under three constraints that shaped every decision in this README. Cost came first, so the database landed on a small private-IP Cloud SQL instance and Redis stayed in-cluster. Time came second, so features and platform work competed for the same hours and the trade-off table records what lost. One machine came third in the sense that matters for testing: local Compose had to be enough to reproduce any bug, which is why the suites are organised to run without cloud access. If I rebuilt it today I would put a reader behind the presence keys I already write, turn on Dataplane V2 so the NetworkPolicy objects I declared actually enforce, and move Binary Authorization out of audit-only once the signing path had a quieter month. The application ideas would stay the same; the platform would get the enforcement switches finished.

---

<p align="center">
  <b>DevSync</b> - realtime project tracking on GKE: Ingress → nginx → Flask-SocketIO → managed Postgres + Redis.<br/>
  Built with Python · Flask · React · Postgres · Redis · Kubernetes · Terraform · Google Cloud · GitHub Actions.<br/>
  MIT © Ahmed Ikram
</p>
