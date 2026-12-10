# Deep Dives

_Full technical detail for every part of DevSync: GKE production platform, backend, frontend, CI/CD, database design, testing strategy, load testing, security model, observability, project structure, costs, and the trade-offs behind each decision. For the one-page overview and demo gallery, see [../README.md](../README.md). Prepared as platform proof for a senior software engineering lead review._

_Honest live framing (updated Dec 2026): code, manifests and counts below are the Dec 2026 ground truth checked against the repository on 2026-12-10. Dated Sep 2026 receipts and captures stay dated Sep 2026. The standing environment was not reachable during the Dec 2026 audit. CD deploys stay gated by the `GKE_DEPLOY_ENABLED` repository variable, so a green workflow file alone never proves a live deploy._

## 1. GKE Platform

**What it is (Dec 2026 code truth; Sep 2026 receipts dated below):** the standing production cluster design is GKE **Standard**, zonal in `us-central1-a`, on the `REGULAR` release channel, with a single zone-pinned node pool (`devsync-pool`, `e2-medium`, autoscale 2-6, auto-repair + auto-upgrade, daily 02:00 maintenance window; deletion protection + `lifecycle.prevent_destroy` on, with a rebuild window staged in TF for regional + Dataplane V2, see `docs/planning/k8s.md`). Traffic enters through a GCE Ingress (GLBC) pinned to `gcp.devsyncapp.me` in the prod overlay, behind a Cloud Armor rate-based-ban policy, TLS via a Google-managed certificate. Prod data lives on Cloud SQL (`devsync-db`, private IP, reached directly with no proxy sidecar) via the `managed-db` overlay; in-cluster Postgres is the dev/PR rendered shape; in-cluster Redis (`redis:7.4-alpine3.21`, digest pinned in `k8s/base/redis.yaml`) backs the Socket.IO bus, the shared limiter, and presence writes; schema changes ship as a migrate Job. The environment was not reachable in the Dec 2026 audit, and CD stays behind `GKE_DEPLOY_ENABLED`.

```mermaid
flowchart LR
    subgraph Internet["Internet"]
        User["Browser"]
        GH["GitHub API"]
    end

    subgraph GCP["GCP us-central1"]
        DNS["Namecheap A-record\ngcp.devsyncapp.me"]
        LB["GCE Ingress (GLBC)\ngcp.devsyncapp.me -> frontend:80\nManagedCertificate + Cloud Armor"]
        subgraph Cluster["GKE Standard devsync-prod\nus-central1-a, REGULAR"]
            FE["Frontend 2/2\nnginx :80"]
            BE["Backend 2/2\ngunicorn gevent :8000"]
            Job["migrate Job\nbackoffLimit 3"]
            R[("Redis 1/1\n:6379")]
            PG[("In-cluster PG\ndev / PR only")]
        end
        SQL[("Cloud SQL devsync-db\nPG16 private IP")]
        SM["Secret Manager\nTF 6 containers, ESO 7 keys, 5m sync"]
        AR["Artifact Registry\ndevsync-repo"]
    end

    User -->|"HTTPS"| DNS
    DNS --> LB
    LB --> FE
    FE -->|"/api/*, /socket.io/*"| BE
    BE -->|"private IP sslmode=require"| SQL
    BE -->|"rooms, limiter, presence"| R
    Job -->|"flask_migrate upgrade"| SQL
    SM -->|"secretKeyRef"| BE
    AR -->|"digest-pinned pulls"| Cluster
    BE -->|"GitHub OAuth + API"| GH
```

**Evidence - cluster:**

- `infra/terraform/modules/gke/main.tf:1` - `google_container_cluster.devsync` resource (`devsync-${var.environment}`).
- `infra/terraform/modules/gke/main.tf:8` - `location = var.zone`: zonal pin (regional creates died in `GCE_STOCKOUT`, documented in the comment at `infra/terraform/modules/gke/main.tf:3-7`).
- `infra/terraform/modules/gke/main.tf:9-11` - Standard by omission: `enable_autopilot` deliberately unset (setting it `false` still conflicts with `remove_default_node_pool`).
- `infra/terraform/modules/gke/main.tf:14-16` - `release_channel { channel = "REGULAR" }`.
- `infra/terraform/modules/gke/main.tf:18-22` - daily maintenance window `02:00`.
- `infra/terraform/modules/gke/main.tf:66-74` - node pool `devsync-pool`: `autoscaling { min 2 / max 6 }`, `auto_repair` + `auto_upgrade`.
- `infra/terraform/modules/gke/main.tf` - node pool `devsync-pool`: `machine_type = "e2-medium"` (in-place upgrade from the smaller Sep 2026 capture size), `disk_size_gb = 20`, `GKE_METADATA`, deletion protection + `prevent_destroy`; `main.tf` also stages the commented rebuild block (regional + `datapath_provider ADVANCED_DATAPATH`) for the documented rebuild window.
- `infra/terraform/variables.tf:6-10` - `region` default `us-central1`; `infra/terraform/variables.tf:12-16` - `zone` default `us-central1-a`.
- `infra/terraform/main.tf` - root module wiring (`module "gke"`, ordered before IAM so the workload-identity pool exists first).
- Node service account: `infra/terraform/modules/gke/main.tf:60-64` - `roles/container.defaultNodeServiceAccount` on the default compute SA (standing-window trade; dedicated least-privilege node SA recorded as the named upgrade); resolved to an email at `infra/terraform/modules/gke/outputs.tf:29-36`, exposed as `node_sa_email`. Image pulls authenticate as it via `infra/terraform/main.tf` (`nodes_ar_reader`, `roles/artifactregistry.reader`).
- Outputs: `infra/terraform/outputs.tf` (`cluster_name`, `endpoint`, `runner_email`, `wif_provider`); cluster CA at `infra/terraform/modules/gke/outputs.tf:11-12`.
- Supporting platform: `infra/terraform/main.tf` - Artifact Registry repo `devsync-repo` (created ahead of any CI push); `infra/terraform/main.tf` - External Secrets operator via `helm_release` chart `1.0.0`; `infra/terraform/services.tf` - 14 required GCP APIs enabled in code (`required_services` in `google_project_service.required`). Terraform itself needs `>= 1.5.0`; the provider lock records google `8.11.0` and helm `3.3.0` (`infra/terraform/versions.tf`).

**Evidence - ingress, DNS, TLS:**

- `k8s/base/ingress.yaml:13` - load-bearing annotation `kubernetes.io/ingress.class: "gce"` (the `gce` IngressClass object does not exist in the cluster, so spec-only is ignored by GLBC - proven 2026-09-12 by an LB teardown + rebuild).
- `k8s/base/ingress.yaml:14` - `networking.gke.io/managed-certificates: devsync-prod-cert`.
- `k8s/base/ingress.yaml:18` - `ingressClassName: gce`.
- `k8s/base/ingress.yaml` - `path: /` to `devsync-frontend:80`; the base stays host-less (the `pr` overlay drops this Ingress entirely) and the PROD overlay pins `/spec/rules/0/host` to `gcp.devsyncapp.me` via `k8s/overlays/prod/patch-ingress-host-rule.yaml`; the former catch-all is closed, so other domains pointed at the LB IP no longer route.
- `k8s/base/managedcertificate.yaml:4` - cert name `devsync-prod-cert`; `k8s/base/managedcertificate.yaml:11-12` - placeholder domain (prod overlay patches it).
- `k8s/overlays/prod/patch-ingress-host.yaml:4-9` - JSON-6902 replace of `/spec/domains` with `devsyncapp.me`, `www.devsyncapp.me`, `gcp.devsyncapp.me`.
- `k8s/overlays/prod/patch-config-host.yaml:9-10` - the **only** place the live host is set: `FRONTEND_URL: "https://gcp.devsyncapp.me"`, `GITHUB_REDIRECT_URI: "https://gcp.devsyncapp.me/api/v1/github/callback"` (base keeps placeholder `https://devsync.local` at `k8s/base/configmap.yaml:13-14` so PR/port-forward envs never inherit prod OAuth URLs).
- DNS is a manual Namecheap A-record for `gcp.devsyncapp.me` (`infra/terraform/main.tf`: no `dns.tf` by design).

**Evidence - data plane (Cloud SQL via managed-db, Redis, in-cluster PG, migrate Job):**

- Ownership split (infra-blockers 2026-10-12): the instance + database are Terraform-owned (`infra/terraform/cloudsql.tf`, imported into state) - `POSTGRES_16`, `db-g1-small` (in-place tier upgrade), 10GB SSD, private-IP-only, backups 03:00 with PITR on, deletion protection on at TF + API level. `infra/scripts/provision-cloudsql.sh` keeps what TF does not own: APIs, PSA range/peering (`10.50.40.0/24`, `google_compute_global_address.cloudsql_peering_range` in `infra/terraform/cloudsql.tf`), login user, and the private-IP DSN (`sslmode=require`) push to Secret Manager. The Sep 2026 console capture showed 1vCPU/628MB; that console spec is a dated capture label. TF is the current spec source.
- Overlay: `k8s/overlays/managed-db/kustomization.yaml:8-12` (stacks on `../prod`), `k8s/overlays/managed-db/patch-database-url.yaml:9-20` (deletes the in-cluster `devsync-postgres` StatefulSet + Service), `k8s/overlays/managed-db/patch-database-url.yaml:45-60` (Cloud SQL instance annotation on the backend Deployment; scrubs prod's literal DSN before re-adding - a single re-patch would merge `value` + `valueFrom` into an illegal env the kubelet rejects), `k8s/overlays/managed-db/patch-database-url.yaml:62-83` (database URL returns as the Secret Manager `secretKeyRef`; comment at `k8s/overlays/managed-db/patch-database-url.yaml:64-67`: private-IP-direct by design, proxy sidecar only if public-IP or IAM-DB-auth is ever needed), `k8s/overlays/managed-db/patch-database-url.yaml:87-136` (same two-phase rewiring for the migrate Job).
- Under `managed-db` the `wait-for-db` initContainer is dropped on both Deployment and Job (`k8s/overlays/managed-db/patch-database-url.yaml:31-42`, `k8s/overlays/managed-db/patch-database-url.yaml:95-98`): it polls `devsync-postgres:5432`, a Service the overlay deletes - kept, every restart would CrashLoop 120s on dead DNS.
- Cutover: `pg_dump` from `devsync-postgres-0` to restore into `devsync-db` from a one-off `postgres:16` pod inside the cluster (peering makes the private IP reachable); row counts verified both sides before the flip (`docs/planning/k8s-prod-platform.md:390`).
- Redis: `k8s/base/redis.yaml` (`replicas: 1`, `Recreate` so two publishers never coexist mid-rollout; image `redis:7.4-alpine3.21` digest pinned; args `--save "" --appendonly no`: pub/sub transit + TTLs are reconstructible, persistence would add cost with no recovery value); ClusterIP `devsync-redis:6379`; URL is non-sensitive cluster DNS in the ConfigMap at `k8s/base/configmap.yaml` (`REDIS_URL: "redis://devsync-redis:6379/0"`).
- In-cluster Postgres (dev/PR rendered shape): `k8s/base/postgres.yaml` (StatefulSet `devsync-postgres`, image `postgres:16.15` digest pinned, 10Gi claim, headless Service + `publishNotReadyAddresses` so the deploy-time `wait-for-db` poll sees DNS during PG boot). PR namespaces still render this in-cluster shape and also receive one shared external database through a single `PR_DATABASE_URL` secret value (see `k8s-pr.yml`, `DATABASE_URL` from `secrets.PR_DATABASE_URL`). There is no per-PR database isolation claim to make: all PR namespaces share that one external database, with schema migrations run by the migrate Job per PR namespace. Prod uses Cloud SQL through the `managed-db` overlay, which drops the in-cluster StatefulSet.
- Maintenance CronJob: `k8s/base/maintenance-cronjob.yaml` - CronJob `devsync-maintenance`, schedule `0 3 * * *`, retention work against the application database. It runs alongside the migrate Job and the two Deployments in the base workload set.
- Migrate Job: `k8s/base/migrate-job.yaml:9-11` (`backoffLimit: 3`, `activeDeadlineSeconds: 600`, `ttlSecondsAfterFinished: 86400`), `k8s/base/migrate-job.yaml:68-88` (mirrors `entrypoint.sh`: `flask_migrate upgrade` + `DB_BOOTSTRAP_FALLBACK` seed path), `k8s/base/migrate-job.yaml:120-121` (`DB_BOOTSTRAP_FALLBACK: "true"`).

**Deployed components:**

| Component | Where | Details |
|---|---|---|
| Backend runtime | GKE Deployment 2/2 | Port 8000, gunicorn gevent, `devsync-ksa` identity |
| Frontend runtime | GKE Deployment 2/2 | nginx port 80, GCE Ingress fronted |
| Database (prod) | Cloud SQL `devsync-db` | PG16, private IP, `managed-db` overlay |
| Database (dev/PR) | In-cluster StatefulSet rendered | `postgres:16.15` digest pinned, 10Gi claim; PR namespaces share one `PR_DATABASE_URL` external database |
| Maintenance | CronJob `devsync-maintenance` | Schedule `0 3 * * *`, retention work |
| Realtime bus | In-cluster Deployment 1/1 | `redis:7.4-alpine3.21` digest pinned, ClusterIP `:6379` |
| Images | Artifact Registry | `devsync-repo`, digest-pinned pulls |
| CI/CD auth | WIF OIDC pool | Repo-scoped, no static keys |
| TLS | ManagedCertificate | `devsync-prod-cert`, 3 domains |

**Why this way:** Standard gives a real drain/upgrade path and clean PDB semantics; the PDB drain proof below needs Standard. Zonal came from two regional create attempts that hit a hard stockout in `us-central1-f`; the control plane living in one zone is the accepted trade for a time-boxed standing env, and the regional + Dataplane V2 rebuild stays staged as a deliberate window (ForceNew, refused by the CD no-destroy guard). `e2-medium` is current (in-place upgrade, because the Sep 2026 capture size offered 1.36 GiB allocatable and starved backend scheduling during rollouts). Managed Postgres serves the standing env; the in-cluster shape serves dev/PR rendering, with PR data on the shared external database named above. Redis contents are transit; one replica is a documented single point of failure. Memorystore stays unapplied because a standing managed Redis on expiring credits for zero users is poor spend; the flip is a ConfigMap value plus a PSA egress rule. Migrations run once as a Job because entrypoint migrations race past one replica. A manual A-record plus a Google-managed cert proves the DNS to TLS to Secure-cookie path at $0. The Ingress host is pinned to `gcp.` in the prod overlay, behind a Cloud Armor rate-based-ban policy; HSTS + CSP ship from the frontend nginx.

**Proof receipt (dated Sep 2026; environment not reachable Dec 2026):** cluster `devsync-prod` live in `us-central1-a` since the 2026-09-12 standup; pool autoscaler 2-6 per TF (3 nodes at capture 2026-09-12, ~4 after the Phase 2 scale-up 2026-09-13; Sep 2026 scheduling check recorded 940m/1.36 GiB allocatable per node at capture size). 2026-09-12: `ManagedCertificate` `Active`; `curl https://gcp.devsyncapp.me/health` 200 with valid cert. 2026-09-13: prod flipped to `managed-db`; CD rollout path switched prod to managed-db with the migrate Job gating Deployments. PDB drain-denied proven 2026-09-12 with zero live impact. Current PDB shape in `k8s/base/poddisruptionbudget.yaml` is `maxUnavailable: 1` for both tiers at `replicas: 2`, which allows one voluntary eviction and still lets the single-replica PR overlay drain. Both HPAs exist: frontend 2-6 CPU 60 and backend 2-4 CPU 60 (`k8s/base/horizontalpodautoscaler.yaml`).

<img src="assets/gke-carousel.gif" width="600" alt="GKE platform"/>

<p align="center">
  <img src="assets/images/gc-k8s-workloads.png" width="600" alt="GKE workloads view"/>
  <br/><em>Workloads (updated Dec 2026): 8 workloads including the devsync-maintenance CronJob; backend and frontend 2/2 Running on devsync-pool.</em>
</p>

<p align="center">
  <img src="assets/images/gcp-clusters.png" width="600" alt="GKE clusters list"/>
  <br/><em>Cluster list (Sep 2026 capture): devsync-prod Standard in us-central1-a (3 nodes at capture, autoscale 2-6).</em>
</p>

<img src="assets/gcp-infra-carousel.gif" width="600" alt="Cloud SQL"/>

<p align="center">
  <img src="assets/images/gcp-cloud-sql.png" width="600" alt="Cloud SQL devsync-db"/>
  <br/><em>Cloud SQL devsync-db (Sep 2026 capture): POSTGRES_16, private IP only, backups 03:00. Console spec at capture showed 1vCPU/628MB; TF current spec is `db-g1-small`, POSTGRES_16, 10GB (`infra/terraform/cloudsql.tf`).</em>
</p>

<p align="center">
  <img src="assets/images/gcp-3-vpcs.png" width="600" alt="VM instances list showing cluster nodes"/>
  <br/><em>Visible content (Sep 2026 capture): VM instances list with the cluster node entries. PSA range `10.50.40.0/24` comes from `google_compute_global_address.cloudsql_peering_range` in `infra/terraform/cloudsql.tf`; the screenshot itself shows the node list.</em>
</p>

---

### Backend Architecture

**Stack:** Flask 3.1.3 (app factory pattern) - SQLAlchemy 2.1.8 ORM - Flask-Migrate (Alembic) - Flask-SocketIO - Gunicorn with gevent worker (code default one worker; k8s ConfigMap sets `GUNICORN_WORKERS: "2"`) - Redis-backed rooms/limiter/presence writes.

**Application factory and blueprint layout:**

The Flask app is created via `create_app()` in `backend/src/app.py` - a factory that wires JSON logging, config, JWT, CORS, the API blueprint, middlewares, and SocketIO. Routes live per domain under `backend/src/api/routes/` (auth, users, projects, tasks, comments, dashboard, admin, notifications, github, audit, report), each exposing `register_routes(bp)`; they mount on one versioned blueprint `api_bp = Blueprint("api", __name__, url_prefix="/api/v1")` in `backend/src/api/__init__.py`, registered by `init_app`, with `register_all_routes` in `backend/src/api/routes/__init__.py` as the parallel registration path. Controllers (`backend/src/api/controllers/`) hold business logic; middlewares (`backend/src/api/middlewares/`) hold auth, rate limiting, validation, and error handling. JWT is cookies-only over HTTP: `JWT_TOKEN_LOCATION = ["cookies"]` in `backend/src/app.py` (`jwt` setup in `create_app`), lifetimes resolved in `backend/src/config/config.py` (`resolve_access_expire_minutes` default 15 minutes; `resolve_refresh_expire_days` default 7 days). The Socket.IO handshake is the stated exception: it accepts a bearer token, verifies signature, expiry and blocklist, and re-checks blocklist state on events (see Security Model). Blocklist reads fail open for general requests; refresh reuse detection fails closed, and the socket re-check denies the event when its blocklist read fails (`is_token_revoked` in `backend/src/auth/token_blocklist.py`; `token_in_blocklist_loader` and `_emit_blocklist_fail_open` in `backend/src/app.py`).

**Request lifecycle:**

```mermaid
flowchart LR
    Browser["Browser"] -->|"HTTPS"| LB["GCE LB"]
    LB --> FE["nginx :80\n/api/*, /socket.io/* proxy"]
    FE -->|"ClusterIP :8000"| Gun["Gunicorn gevent\ncode default 1 worker, k8s ConfigMap 2"]
    Gun --> Flask["create_app()\nblueprint /api/v1"]
    Flask -->|"route dispatch"| MW["Decorators\nJWT + role_required"]
    MW -->|"business rules"| Svc["Service layer\nvalidation, Fernet, GitHub"]
    Svc -->|"ORM"| Model["SQLAlchemy models\n12 tables"]
    Model --> SQL[("Cloud SQL\nprivate IP")]

    Flask -->|"JWT handshake"| Sock["Socket.IO\nrooms project_ID"]
    Sock -->|"Redis MQ fan-out"| R[("Redis")]
    R --> Sock
    Sock -->|"push"| Browser
```

**How it works end to end:** browser to GCE LB to frontend nginx (path proxy) to the backend ClusterIP to gunicorn (`backend/gunicorn.conf.py` reads `GUNICORN_WORKERS`; code default is one worker, the k8s ConfigMap sets 2; the Redis message queue carries room fan-out across pods, and HPA scales backend pods 2-4 on CPU 60 alongside the frontend HPA 2-6) to `create_app()` blueprints to JWT + role decorators (`backend/src/api/middlewares/__init__.py`: `admin_required`, `role_required`) to services to SQLAlchemy models to Cloud SQL over the private IP. Socket.IO rides the same port: bearer handshake with blocklist verification, then project rooms. GitHub metrics in the k8s backend use a hybrid path (one Search API call for windowed PR counts, plus a Link-header request for commit counts; `github_client` hybrid helpers in `backend/src/services/github_client.py`). A recorded comment-timed improvement from 3591ms to 444ms sits in project notes as a one-off recorded comment; treat it as context from that run, with no repeatable artifact claim attached here.

**Container lifecycle (`entrypoint.sh` vs the migrate Job):**

`backend/entrypoint.sh` runs migrations (`flask_migrate upgrade`) unless `MIGRATE_ON_BOOT=false`, then the optional `DB_BOOTSTRAP_FALLBACK` seed (creates the schema seed only if the `users` table is missing), then `exec gunicorn --config gunicorn.conf.py src.wsgi:app`. In K8s the ConfigMap sets `MIGRATE_ON_BOOT: "false"` (`k8s/base/configmap.yaml:15`) and the migrate Job owns schema changes instead: `entrypoint.sh` migrations race past 1 replica (every pod booting at once runs `upgrade` concurrently), so the Job runs once, ordered before the rollout, with the CD pipeline waiting on `Complete` for 600s.

**Real-time collaboration (Socket.IO, Phase 2 shape):**

- JWT handshake auth, then `register` tracks `user_id -> sid` (`backend/src/socketio_server.py:208-216`).
- Message queue: `backend/src/socketio_server.py:24-30` (`_message_queue()`: `REDIS_URL` or the in-cluster default in production, `None` in dev/CI = single-process mode), wired only when a URL exists at `backend/src/socketio_server.py:34-35` and `backend/src/socketio_server.py:401-406` (the kwarg's mere presence changes ack behaviour; `async_mode` explicit: `threading` for tests, `gevent` for prod). Two replicas share rooms through it (`k8s/base/backend-deployment.yaml:10-14`).
- Socket CORS locked in prod: `backend/src/socketio_server.py:15-21` (production pins origins to `[FRONTEND_URL]`, dev/compose/CI keep `*`); HTTP CORS allowlist + `FRONTEND_URL` parsing at `backend/src/app.py:115-126`, LAN regexes at `backend/src/app.py:132-136`.
- Presence: `PRESENCE_PREFIX`, `PRESENCE_TTL_SECONDS = 30`, `POD_ID` from `HOSTNAME` in `backend/src/socketio_server.py` (`_presence_set` uses `SETEX 30s` with value `pod:sid`, fail-open warning; `_presence_delete` removes only its own `pod:sid` on graceful leave/disconnect, with ghosts expiring via TTL; heartbeat handler refreshes the key). Presence is written and refreshed in the current code. There is no presence-query reader; the only read is the delete-guard value check in _presence_delete (`backend/src/socketio_server.py`), so no live presence surface consumes it yet. State that plainly in any demo.
- Membership: `_membership_denied` in `backend/src/socketio_server.py` (project members pass, admins bypass, unparseable IDs denied); enforced on join **and re-checked on every emit** (task_update, comment_added, project_updated handlers). Join-time membership has a short life; memberships change mid-session, so the emit path checks again. Broadcasts go to `project_<id>` rooms only, so nothing leaks across projects. Mention fan-out caveat: direct mention delivery walks the pod-local `connected_users` map (`user_id -> set of sids`) in `backend/src/socketio_server.py` and `backend/src/services/notification_service.py`, intersected with project membership. A mentioned user connected to a different pod may miss the live socket push; the persisted notification row and REST refetch remain the reliable path.
- Emits and backfill: `_safe_emit` in `backend/src/socketio_server.py` logs and drops on MQ outage and never returns a 500 to the mutating request. Delivery is at-most-once: database writes commit first (DB-first notifications via `notification_service`), the socket emit follows as best effort, and clients deduplicate by notification id with a cap of 100. Missed pushes recover through REST refetch on load or reconnect. There are no sequence IDs and no replay buffer; volume would need to justify building one.
- Rate limiter: `backend/src/api/middlewares/rate_limiter.py` (epoch-aligned bucket `rl:<client>:<endpoint>:<window>`; shared `INCR` + `EXPIRE`-on-first-hit; unset/failing Redis returns `None` to fallback in the general path and never raises; in-memory per-pod sliding window fallback with identical limits; global shape `300` req / `60`s in `apply_global_rate_limit`, per-endpoint buckets so one chatty page cannot 429 the rest). Credential routes fail closed when Redis is unavailable: `5` req / `60`s on login/register and related auth routes, `10` / `60`s on refresh (`rate_limit(..., fail_closed=True)` in `backend/src/api/routes/auth_routes.py`). Kill-switch caveat: `RATE_LIMIT_REQUESTS_PER_WINDOW=0` disables the limiter entirely, and it disables the fail-closed credential limits too (`_limiter_disabled` in `rate_limiter.py`). CI perf uses that setting deliberately so the k6 job measures the app; production keeps the default. Shared client at `backend/src/services/redis_client.py` (lazy, cached, 0.5s timeouts, 30s fail-open retry cache).

**Docker multi-stage build (`backend/Dockerfile`):**

Build stage `python:3.15.0-slim-bookworm` (digest pinned in `backend/Dockerfile`) installs `build-essential/gcc/libpq-dev` and resolves deps with `uv` into `/opt/venv`; runtime stage copies only the venv plus `libpq5`, upgrades `setuptools/wheel` past the Trivy HIGH, copies app code, creates the non-root `devsync` user, and execs `entrypoint.sh`. Document the skew plainly: the image base targets Python 3.15 while CI and ruff target Python 3.11. The image and the lint/CI target differ; neither claim should be flattened into the other.

**Healthcheck** (compose, not Dockerfile; avoids a curl dependency in the slim image; `docker-compose.yml`): `python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/'"`. In K8s, probes in `k8s/base/backend-deployment.yaml` split the paths: `startupProbe` and `livenessProbe` hit `/health`, `readinessProbe` hits `/readyz`. Readiness therefore reflects dependency readiness, with `/health` kept as the liveness signal.

**Why this way:** factory + per-domain blueprints keeps route registration uniform (`register_routes(bp)` everywhere) and testable via `create_app(test_config)`. The k8s ConfigMap runs 2 gevent workers per pod (code default: one) plus a Redis MQ; that MQ carries room fan-out regardless of which pod holds which socket, while affinity was tested and rejected (ADR 0002). Backfill stays client REST refetch with at-most-once emits and id-based dedup (ADR 0003); sequence IDs and replay buffers stay unbuilt until volume demands them. The general limiter fails open because a Redis outage must degrade limits and never cause a self-outage; credential routes fail closed because an uncounted login path is worse. The migrate Job exists because entrypoint migrations race past one replica.

**Proof receipt (dated Sep 2026):** 2026-09-12 two-client broadcast, three green runs, all `BROADCAST PROOF OK`: (1) live URL over polling, (2) live URL over **websocket** (`websocket-client`, `transports=["websocket"]`, proves the `both`-transport upgrade end-to-end against the live URL at that date), (3) port-forwarded backend. Cross-pod receipt runs as its own sequential CI step (two managers share one kombu subscription thread; xdist pooling would tangle it; `k8s-validate`-adjacent steps live in `.github/workflows/ci.yml`). Sep 2026 full-suite receipt recorded `558 passed, 1 skip` in `docs/planning/k8s-prod-platform.md`; that count is a dated receipt and Dec 2026 collection supersedes it for current totals (see Testing Strategy). Server `timestamp` arrived `null` in that run (minor wart, out of scope then).

---

### Frontend Architecture

**Stack:** React 19.3.1 - Vite 8.3.8 - Tailwind CSS - Socket.IO client - Jest 30.5.2 + React Testing Library + MSW, Cypress 16.3.0 for end-to-end. The Vite migration completed in Nov 2026; the old Create React App toolchain is gone from `frontend/package.json` (scripts run `vite`, `jest`, `cypress` directly).

**Containerization (`frontend/Dockerfile`):**

Build stage `node:26.13.1-alpine` (digest pinned in `frontend/Dockerfile`; `npm ci` with layer-cached manifests, `REACT_APP_SOCKET_TRANSPORT` build arg defaulting to `polling`, `npm run build`); serve stage `nginx:1.31.8-alpine` copies `/app/dist` to the html root and the template to `/etc/nginx/templates/` for `envsubst` at container start. `API_UPSTREAM` defaults to the compose backend (`http://backend:8000`); `NGINX_RESOLVER` defaults to Docker DNS (`127.0.0.11`), overridden to GKE node-local DNS in K8s.

**Nginx SPA proxy (`frontend/nginx.conf.template`, FQDN upstream `http://devsync-backend.devsync.svc.cluster.local:8000` + resolver `169.254.20.10` set at `k8s/base/frontend-deployment.yaml:43-51`):**

- `/api/` to backend with `X-Forwarded-*` headers, 120s read timeout (`frontend/nginx.conf.template:25-33`).
- `/socket.io/` to backend with `Upgrade`/`Connection` WS headers, 86400s timeout - sockets stay open (`frontend/nginx.conf.template:36-46`).
- `= /health` proxied to the API (must not fall through to the SPA fallback, so `curl https://gcp.devsyncapp.me/health` hits the liveness gate - `frontend/nginx.conf.template:50-58`).
- `/static/` served directly with `Cache-Control: public, immutable`, 1-year expiry (`frontend/nginx.conf.template:61-64`).
- Everything else `try_files $uri /index.html` - React Router owns 404s (`frontend/nginx.conf.template:67-69`).
- `resolver ${NGINX_RESOLVER} valid=30s` (`frontend/nginx.conf.template:4`): FQDN, not short name, because the `resolver` directive does no search-domain expansion; Gzip + `X-Frame-Options`/`X-Content-Type-Options`/`X-XSS-Protection` headers on every response.

**Nginx routing flow:**

```mermaid
flowchart TD
    Browser["Browser\nhttps://gcp.devsyncapp.me"] -->|"port 443"| LB["GCE LB + managed cert"]
    LB -->|"port 80"| Nginx["nginx :80\nenvsubst at start"]

    Nginx -->|"/api/*"| API["Backend :8000\nX-Forwarded headers\n120s timeout"]
    Nginx -->|"/socket.io/*"| WS["Backend :8000\nUpgrade: websocket\n86400s timeout"]
    Nginx -->|"= /health"| Health["Backend :8000\nliveness gate"]
    Nginx -->|"/static/*"| Static["Local files\nimmutable, 1yr"]
    Nginx -->|"/* fallback"| Index["index.html\nReact Router 404s"]

    Resolver["resolver 169.254.20.10 valid=30s\nFQDN upstream, runtime re-resolve"]
    API -.-> Resolver
    WS -.-> Resolver
```

**Transport:** CD builds the frontend with `REACT_APP_SOCKET_TRANSPORT=both` (`.github/workflows/k8s-cd.yml:128-145`), baked at build time - the 2026-09-12 websocket broadcast run proves the upgrade path end-to-end against the live URL.

**Probes and resources:** liveness + readiness on `/:80` (`k8s/base/frontend-deployment.yaml:52-63`); requests `100m/128Mi`, limits `500m/512Mi` (`k8s/base/frontend-deployment.yaml:64-70`); non-root uid 101 with only `NET_BIND_SERVICE` added (`k8s/base/frontend-deployment.yaml:71-80`).

**Role dashboards (what each role sees):**

- Developer (`frontend/src/pages/DeveloperProgress.jsx`, `TaskList.jsx`, `TaskDetailsUser.jsx`): task lists built from `TaskForm.jsx`, `StatusBadge.jsx`, `Pagination.jsx`, and `ProgressBar.jsx`; GitHub link surface from `GitHubRepoCard.jsx` and `GitHubConnectPrompt.jsx`; notifications and realtime updates arrive through the project room socket and `Notifications.jsx`, with REST refetch as backfill.
- Team lead (`frontend/src/pages/ProjectDetails.jsx`, `TaskDetailsUser.jsx`, `Reports.jsx`): project workspace from `ProjectForm.jsx`, `Panel.jsx`, and `ProgressBar.jsx`; analytics from `ReportTable.jsx` and `ReportCharts.jsx`; shared status and paging from `StatusBadge.jsx` and `Pagination.jsx`.
- Admin (`frontend/src/pages/AdminDashboard.jsx`, `AdminUsers.jsx`, `AdminSystemSettings.jsx`, `AdminAuditLogs.jsx`, `AdminProjects.jsx`): overview panels from `AdminDashboardPanels.jsx`, summary tiles from `StatCard.jsx`, tabular reporting from `ReportTable.jsx`, wrapped in `Panel.jsx`.
- Shared shell: `Navbar.jsx`, `Notifications.jsx` (socket-fed, DB-backed), `LoadingSpinner.jsx`, `Panel.jsx`, `StatCard.jsx`, `StatusBadge.jsx`, `Pagination.jsx`; auth state in `frontend/src/context/AuthContext.jsx`; API surface in `frontend/src/services/`. The full component set under `frontend/src/components/` is: `AdminDashboardPanels`, `GitHubConnectPrompt`, `GitHubRepoCard`, `LoadingSpinner`, `Navbar`, `Notifications`, `Pagination`, `Panel`, `ProgressBar`, `ProjectForm`, `ReportCharts`, `ReportTable`, `StatCard`, `StatusBadge`, `TaskForm`.

<img src="assets/dev.gif" width="600" alt="Role views"/>

<p align="center"><em>Developer view (Sep 2026 capture): assigned tasks, progress, and realtime comments.</em></p>

<img src="assets/tl.gif" width="600" alt="Role views"/>

<p align="center"><em>Team-lead view (Sep 2026 capture): task detail, reports analytics, workspace.</em></p>

<img src="assets/admin.gif" width="600" alt="Role views"/>

<p align="center"><em>Admin view (Sep 2026 capture): user management and system settings.</em></p>

**Why this way:** the build stage carries the Node toolchain; the serve stage is ~12MB nginx with zero runtime toolchain and a tiny attack surface. `envsubst` at start (not build) means one image works in compose, PR namespaces, and prod - only env vars change. The FQDN + explicit resolver pair exists because nginx's `resolver` does no search-domain expansion and `127.0.0.11` does not exist inside a pod. `/health` proxying exists because without it the SPA fallback would answer 200 for the LB health path and mask a dead API.

---

### CI/CD Pipeline

**What it is:** `ci.yml` (632 lines, 11 jobs including `changes` path filtering and a `k8s-validate` job that runs on every event) - path-aware verify on every PR and push (lint, security, pytest, cross-pod receipt, Jest, Cypress, k6 gate, kubeconform, Codecov, weekly CodeQL), with path-filtered jobs skipping cleanly on unrelated changes; `k8s-cd.yml` (755 lines, 10 jobs including the `deploy-switch` gate on `GKE_DEPLOY_ENABLED`) - gated push-deploy to the standing env (build to Trivy to sign to SBOM/SLSA to tf-plan to tf-apply to rollout to live verify to collect); `k8s-pr.yml` (446 lines, 7 jobs including its own `deploy-switch`) - ephemeral per-PR namespaces with smoke + sticky comment + GC. CD cloud jobs stay off unless `GKE_DEPLOY_ENABLED` equals `true` (`vars.GKE_DEPLOY_ENABLED` converted in the `deploy-switch` job in both `k8s-cd.yml` and `k8s-pr.yml`).

```mermaid
flowchart LR
    PR["PR / push"] --> Changes{"Path filter"}
    Changes -->|"backend"| BE["ruff + pip-audit\npytest + cross-pod\nk6 10VU/30s"]
    Changes -->|"frontend"| FE["ESLint + npm audit\nJest + bundle build"]
    Changes -->|"backend/frontend"| E2E["Cypress 17 cases / 6 specs\nPG to gunicorn to serve"]
    Changes -->|"k8s/terraform"| KC["kustomize x3\nkubeconform strict"]
    BE & FE & E2E & KC --> Gate{"All green?"}
    Gate -->|"yes, main"| CD["k8s-cd\nbuild to verify"]
    Gate -->|"yes, PR"| PREV["k8s-pr\nns pr-N, smoke, GC"]

    subgraph CDP["k8s-cd.yml"]
        direction TB
        B["Build AR + Trivy HIGH/CRITICAL"]
        S["cosign sign + SBOM + SLSA"]
        P["tf-plan fail-closed"]
        A["tf-apply reviewed plan"]
        R["Rollout managed-db\ndigest tripwire, migrate 600s"]
        V["Verify live\nTLS/OAuth/Cypress/k6 3VU"]
    end
    CD --> B --> S --> P --> A --> R --> V
```

<img src="assets/workflows-carousel.gif" width="600" alt="Workflows"/>

<p align="center">
  <img src="assets/images/ci-workflow.png" width="600" alt="CI workflow runs"/>
  <br/><em>CI (Sep 2026 capture): pytest, cross-pod receipt, Jest, Cypress, k6, kubeconform.</em>
</p>

<p align="center">
  <img src="assets/images/cd-workflow.png" width="600" alt="CD workflow runs"/>
  <br/><em>CD (Sep 2026 capture): build, Trivy, sign, tf-plan/apply, rollout, live verify.</em>
</p>

<p align="center">
  <img src="assets/images/k8s-pr-workflow.png" width="600" alt="PR workflow runs"/>
  <br/><em>PR envs (Sep 2026 capture): ephemeral pr-N namespace, smoke, sticky comment, GC on close.</em>
</p>

**Evidence - `ci.yml` (`.github/workflows/ci.yml`, 632 lines, 11 jobs):**

- Lint + security: ruff check/format + ESLint, pip-audit + npm audit. Job names: `lint`, `security`.
- Backend: unit tests with the coverage gate now on PRs and main as well (`--cov-fail-under=80` in the `backend-tests` job, scope `backend/src`); integration tests on a real PG service container (`DATABASE_URL`); cross-pod receipt as its own sequential step. CI also builds backend and frontend images (`backend-image-build`, `frontend-image-build`).
- Frontend: `CI=true npm test -- --watchAll=false --coverage` in `frontend-tests`, thresholds on PRs and main: branches 75, functions/lines/statements 85; production-bundle build.
- E2E: PG service to gunicorn to served production build (`npx serve`, `CYPRESS_BASE_URL http://localhost:3000`) in `e2e-tests`; screenshots + backend logs on failure. Dec 2026 collection: 17 cases across 6 specs.
- k6: `10VU/30s` vs localhost in the `perf` job, committed-baseline gate, limiter bypassed via `RATE_LIMIT_REQUESTS_PER_WINDOW=0` (CI perf only; the setting also disables fail-closed credential limits, documented in Security Model).
- Coverage upload to Codecov (`coverage` job); **kustomize build x 3 overlays + `kubeconform -strict`** in `k8s-validate`, which runs on every event with path-filtered skips from the `changes` job; weekly CodeQL (`codeql.yml`).

**Evidence - `k8s-cd.yml` (`.github/workflows/k8s-cd.yml`, 755 lines, 10 jobs):**

- Gate: `workflow_run` on CI completion, `main` only (kills PR-echo twins), CI-green + `head_sha` dedupe, path filter (backend/frontend/k8s/terraform/cd-workflow; docs-only pushes never ship). The `deploy-switch` job converts `vars.GKE_DEPLOY_ENABLED` to an output; cloud jobs require it to equal `true`.
- Build (`build-push`): buildx to AR + Trivy `HIGH,CRITICAL` gates on both images; frontend baked with `REACT_APP_SOCKET_TRANSPORT=both`.
- Sign (`sign`, `slsa`): cosign `v3.1.3` pinned, stored keypair; digests re-resolved from the registry by tag (no cross-job outputs hop); both images signed; Syft SBOM attested `--type custom` (the `--type spdx` bundle path fails deterministically against AR); public-key verify (`cosign verify`) + `slsa-verifier verify-image`; SLSA L3 provenance matrix (backend + frontend). This cosign/SLSA path in CD is the blocking supply-chain gate. Binary Authorization on the cluster runs `DRYRUN_AUDIT_LOG_ONLY` (`infra/terraform/binauthz.tf`, `enforcement_mode`), so BinaryAuth evaluates and logs and never blocks a pod. PR workflow images carry no cosign/SLSA attestation; do not describe PR images as attested.
- Plan/apply (`tf-plan`, `tf-apply`): tf-plan outside the `production` environment so the diff is reviewable pre-approval; fail-closed `-detailed-exitcode`; no deletes/replaces allowed (CD must never destroy); plan uploaded as artifact; tf-apply applies **only** the reviewed plan file (drift errors stale instead of applying unreviewed).
- Rollout: single rollout job; digest pins via `kustomize edit set image` against `k8s/overlays/managed-db`; **tripwire** asserts the rendered images (a silent no-op pin once shipped bare names); server-side dry-run + `kubectl diff` preview; completed migrate Job deleted before re-apply (immutable spec); waits: migrate `Complete` 600s, both Deployments `Available` 10m.
- Verify vs live URL (`verify`): TLS gate on `ManagedCertificate Active`, with HTTPS checks skipping explicitly while Google validates; GitHub OAuth config-check; backend `/health` via port-forward, always runs, avoids FE SPA fallback; Cypress with `baseUrl=https://gcp.devsyncapp.me`; settle + warmup (exactly 2/2 backend pods, LB warm); **k6 3VU/30s** against the live URL; collect pod logs to summary + artifacts (`collect` job).

**Evidence - `k8s-pr.yml` (`.github/workflows/k8s-pr.yml`, 446 lines, 7 jobs):** PR path triggers + per-PR concurrency; its own `deploy-switch` gate on `GKE_DEPLOY_ENABLED`; own build-push + Trivy (images unattested, per the BinaryAuth note above); namespace `pr-<n>` + app secrets created directly (the `pr` overlay drops ESO by design, and `DATABASE_URL` comes from the single shared `secrets.PR_DATABASE_URL` value for every PR namespace; the in-cluster Postgres StatefulSet still renders); overlay applied with **digest pins** + tripwire; migrate + Available waits; smoke `/health` + register via port-forward; namespace deleted after the run, pass or fail; sticky comment with digests + smoke pointer; terraform plan preview comment for infra diffs; close-event GC sweep for cancelled-run leftovers (`gc`, `sweep` jobs). Same-repo PRs only; fork PRs get no secrets, creds, or namespace. Replicas pinned to 1 per tier (`k8s/overlays/pr/patch-replicas-one.yaml`) so concurrent PRs fit the pool.

**Why this way:** the pipeline is permanent repo code; the env is the temporary part. Plan-before-apply with an approval boundary; digest pins with render tripwires (silent no-ops shipped bare names twice before the tripwires); verify-against-live with explicit TLS-skip instead of burning runs on DNS races; PR envs share the standing cluster at ~$0 marginal instead of a standing staging bill.

**Proof receipt (dated):** PR-77 green end-to-end with GC (Sep 2026 run record in `docs/planning/k8s.md` Runs); qualifying `main` pushes redeploy and verify when `GKE_DEPLOY_ENABLED` is true. Dec 2026 audit did not re-run live deploys.

---

### Database Design

**Schema:** 12 tables - 11 SQLAlchemy models (`users`, `tasks`, `github_tokens`, `github_repositories`, `task_github_links`, `comments`, `notifications`, `projects`, `reports`, `audit_logs`, `system_settings` - `__tablename__` entries at `backend/src/db/models/models.py:18-292`) plus the `project_members` association table (`backend/src/db/models/models.py:10-16`) covering users, projects, tasks, comments, notifications, GitHub tokens/repos/links, reports, audit logs, and system settings.

**Indexing strategy:**
- Foreign keys indexed (FK columns in `tasks`, `comments`, `notifications`, `task_github_links`, etc.).
- Frequently filtered columns indexed: `status`, `role`, `isRead`, `reportType`.
- Time-based queries indexed: `createdAt`, `updatedAt`, `deadline`, `generatedAt`.
- Join columns indexed: `projectId` in `project_members`, `assignedTo` in `tasks`.

**Migrations:** Flask-Migrate (Alembic) handles schema evolution. Locally and in compose, `entrypoint.sh` runs `flask db upgrade` on boot; in K8s the migrate Job runs `upgrade()` once per deploy (`k8s/base/migrate-job.yaml:68-88`) with the `DB_BOOTSTRAP_FALLBACK` seed path for fresh databases.

**Where it runs:** prod is Cloud SQL `devsync-db` (PG16, `db-g1-small`, 10GB SSD, private-IP-only, backups 03:00 + PITR, deletion protection, `sslmode=require`; TF-owned in `infra/terraform/cloudsql.tf`) reached over the peered VPC (`10.50.40.0/24`, `google_compute_global_address.cloudsql_peering_range`); dev and PR rendering use the in-cluster `postgres:16.15` digest-pinned StatefulSet with a 10Gi claim (`k8s/base/postgres.yaml`), while PR namespaces connect to one shared external database through `PR_DATABASE_URL`. The app only ever sees `DATABASE_URL` from the synced secret; the overlay decides which database that points at. A daily retention CronJob (`0 3 * * *`, `k8s/base/maintenance-cronjob.yaml`) also runs against this database in the rendered workload set.

**ER diagram:**

```mermaid
erDiagram
    USERS ||--o{ TASKS : "creates/assigned"
    USERS ||--o{ PROJECTS : "owns"
    USERS ||--o{ COMMENTS : "writes"
    USERS ||--o{ NOTIFICATIONS : "receives"
    USERS ||--o{ GITHUB_TOKENS : "has"
    USERS ||--o{ REPORTS : "creates"
    USERS ||--o{ AUDIT_LOGS : "acts in"
    USERS ||--o{ SYSTEM_SETTINGS : "updates"
    TASKS ||--o{ COMMENTS : "includes"
    TASKS ||--o{ NOTIFICATIONS : "triggers"
    TASKS ||--o{ TASK_GITHUB_LINKS : "links"
    PROJECTS ||--o{ PROJECT_MEMBERS : "contains"
    PROJECT_MEMBERS }o--|| USERS : "member"
    TASK_GITHUB_LINKS }o--|| GITHUB_REPOSITORIES : "references"
    TASKS ||--o{ REPORTS : "summarized in"
```

**Why this way:** managed Postgres for the standing env; in-cluster PG where data is throwaway (PR/dev rendering). The `DATABASE_URL`-only contract means the app never knows which one it talks to; the overlay swap is zero code. Migrations run once as a Job because entrypoint migrations race past one replica. `sslmode=require` on the private endpoint because unencrypted private traffic is still unencrypted traffic. PR namespaces share one external database, so PR envs must tolerate shared-schema exercise; isolation between PRs at the database layer does not exist and the docs claim none.

**Proof receipt (dated 2026-09-13):** cutover `pg_dump` from `devsync-postgres-0` to restore into `devsync-db` from a one-off Postgres 16 pod inside the cluster; row counts verified both sides before the overlay flip (`docs/planning/k8s-prod-platform.md`).

---

### Testing Strategy

_Dec 2026 evidence, scoped by method: backend unit 757 passed locally (`uv run --no-sync pytest tests/unit -q` in `backend/`, 3.38s); backend tests collected 930 in total (757 unit plus 173 integration, the integration set including the 2 cross-pod receipt tests), with integration execution requiring Postgres locally and running in CI against its Postgres service; Jest 80 suites and 1020 tests passed locally; Cypress 17 cases across 6 specs counted locally, with execution in the CI e2e-tests job against the served build. Load iterations stay outside the test counts._

| Layer | Framework | Count and Dec 2026 status | Coverage / Quality Gate |
|---|---|---|---|
| Backend unit | Pytest + xdist | 757 passed locally Dec 2026 | 80% (`--cov-fail-under=80`, scope `backend/src`) on PRs and main; mocks external deps |
| Backend integration | Pytest | 173 collected Dec 2026 (includes 2 cross-pod receipt); execution needs Postgres locally, CI runs it against its Postgres service | Real PG service container; cross-pod file runs as its own sequential step |
| Cross-pod receipt | Pytest (sequential) | 2, counted inside integration | Own CI step, shared kombu subscription thread |
| Frontend unit + component | Jest 30.5.2 + RTL + MSW | 80 suites, 1020 tests passed locally Dec 2026 | Branches 75%, functions/lines/statements 85%, on PRs and main |
| End-to-end | Cypress 16.3.0 | 17 cases across 6 specs counted Dec 2026; CI e2e-tests job executes them against the served build | Full stack in CI: PG to gunicorn to served build |
| Load | k6 | n/a (measurements, never counted) | In-script thresholds + committed baseline gate (`backend/tests/perf/baseline.json`) |
| Lint | ruff + ESLint | n/a | Zero warnings |
| Security | pip-audit + npm audit + CodeQL | n/a | Zero high/critical |

Every PR runs the gates for its paths; coverage gates apply on PRs and main for backend unit (`backend/src` scope) and frontend (75 branches / 85 others). Any failure or coverage regression aborts the pipeline before deployment.

<img src="assets/tests-carousel.gif" width="600" alt="Tests"/>

<p align="center">
  <img src="assets/images/backend-tests.png" width="600" alt="Backend test run"/>
  <br/><em>Backend (Dec 2026): unit 757 passed locally; integration 173 collected, executed by CI against its Postgres service. Screenshot regenerated Dec 2026; Sep 2026 receipt counts stay in the dated records.</em>
</p>

<p align="center">
  <img src="assets/images/frontend-tests.png" width="600" alt="Frontend test run"/>
  <br/><em>Frontend (Dec 2026): Jest 80 suites and 1020 tests passed locally. Screenshot regenerated Dec 2026.</em>
</p>

<p align="center">
  <img src="assets/images/cypress-tests.png" width="600" alt="Cypress test run"/>
  <br/><em>E2E (Dec 2026): 17 Cypress cases across 6 specs counted, with execution in the CI e2e-tests job against the served build; the cases were counted in this audit, with no local execution. Screenshot regenerated Dec 2026.</em>
</p>

**Test architecture:**

- **Backend unit (757 passed, Dec 2026 local run):** `uv run --no-sync pytest tests/unit -q` in `backend/` (3.38s), and in CI `pytest backend/tests/unit -n auto -x` with coverage on PRs and main (`--cov-fail-under=80` in the `backend-tests` job in `.github/workflows/ci.yml`, scope `backend/src`). Mocks external deps (database, GitHub API, OAuth providers).
- **Backend integration (173 collected, Dec 2026; includes cross-pod):** execution needs Postgres locally; CI runs the set against a real PG service container (`DATABASE_URL` in the `backend-tests` job). Backend total by collection: 930 (757 + 173).
- **Cross-pod receipt (2, inside the 173):** `backend/tests/integration/test_socket_cross_pod_receipt.py` as its own sequential step in `.github/workflows/ci.yml`; broadcast smoke matrix at `backend/tests/integration/test_socket_broadcast_smoke.py` (join to task/comment/mention/project emits to leave to disconnect, non-member guards, presence shape, MQ-down degrade, CORS/MQ env matrix); limiter Redis contract at `backend/tests/unit/middlewares/test_rate_limiter_redis.py`. The Sep 2026 full-suite receipt (`558 passed, 1 skip` in `docs/planning/k8s-prod-platform.md`) stays a dated receipt; Dec 2026 run and collection figures supersede it for current totals.
- **Frontend (80 suites, 1020 tests passed, Dec 2026 local Jest run):** `CI=true npm test -- --watchAll=false --coverage`, thresholds on PRs and main: branches 75 / functions+lines+statements 85 (`.github/workflows/ci.yml`, `frontend-tests` job). No snapshot tests; assertions target behaviour (element existence, click handlers, accessibility roles, state transitions). MSW intercepts API calls. Production bundle built.
- **E2E (17 cases across 6 specs, counted Dec 2026):** cases counted locally in this audit, with no local execution; the CI `e2e-tests` job executes them against the served build (PG service to gunicorn to served production build in `.github/workflows/ci.yml`); screenshots + backend logs on failure. Covers login, project creation, task assignment, GitHub link flow.

**Runbook:**

```bash
make up   # start the stack first for the Cypress line below
pytest backend/tests/unit -n auto -x -q          # unit, no PG needed
pytest backend/tests/integration -n auto -x -q   # integration, PG service
pytest backend/tests/integration/test_socket_cross_pod_receipt.py -q  # sequential receipt
(cd frontend && CI=true npm test -- --watchAll=false --coverage)
(cd frontend && npx cypress run)   # from the repo root, after make up
```

**Why this way:** fast unit tests on cheap fixtures, honest gates where they matter (real PG in CI, signed digests in CD, live-URL k6 on deploy when the gate is enabled); thresholds live next to the code they gate so local and CI agree. Path-aware gating (`dorny/paths-filter` via the `changes` job) skips backend jobs on frontend-only changes and vice versa, with `k8s-validate` running on every event. The socket smoke (broadcast shapes + cross-pod receipt) is the standing scale proof; rooms, membership re-checks, and MQ fan-out run on every relevant pipeline execution.

---

### Load Testing (k6)

**What it is:** every backend change is load-tested before merge. The `perf` CI job stands up Postgres and the real gunicorn server, then drives authenticated traffic with k6 (`backend/tests/perf/api-load.js`): register a throwaway user, log in, hammer the JWT-protected developer read surface (`GET /api/v1/dashboard`, `GET /api/v1/dashboard/client`) under constant VUs. `/reports` is excluded deliberately - it requires Team Lead/Admin, so hitting it as a developer would load-test a permission denial.

<p align="center">
  <img src="assets/images/k6-load-test.png" width="600" alt="k6 load test result"/>
  <br/><em>k6 card (regenerated Dec 2026): authenticated dashboard reads, in-script thresholds, committed baseline gate. Baseline values in `backend/tests/perf/baseline.json` (captured 2026-10-26): p95 41.51ms, p99 87.25ms, 43.19 rps.</em>
</p>

**Evidence:**

- Script + thresholds in-script (`backend/tests/perf/api-load.js`, `thresholds` block): error rate < 1% (`http_req_failed rate<0.01`), `p(95)<500`, `p(99)<1000`. Thresholds live in the script so local `k6 run` and the pipeline share one definition. These are CI execution ceilings (CI gunicorn runs at the code default of one worker on a shared runner), and production SLOs use a separate definition.
- Real user path (`backend/tests/perf/api-load.js`): register to login to cookie JWT to dashboard reads; seed-user-first trick absorbs the first-registration admin promotion so the load user stays a developer.
- Committed baseline (`backend/tests/perf/baseline.json`, captured 2026-10-26): p95 41.51ms, p99 87.25ms, 43.19 rps, error rate 0. `check_baseline.py` trips the build on the recorded regression bands (p95, p99, error rate, throughput) in the `perf` job in `.github/workflows/ci.yml`. First-run (no baseline) passes with a warning.
- CI shape 10VU/30s with the limiter bypassed (`RATE_LIMIT_REQUESTS_PER_WINDOW=0` in the `perf` job; CI perf only, and the setting disables fail-closed credential limits too, see Security Model); load iterations are measurements and stay outside the test counts; results ship as the `load-test-results` artifact.
- Live shape 3VU/30s in the CD `verify` job (`--vus 3 --duration 30s` in `.github/workflows/k8s-cd.yml`), gated by `GKE_DEPLOY_ENABLED`.

**Why this way:** unit + integration tests run on fast fixtures, and the `perf` job spins up a real Postgres + gunicorn so the k6 gate exercises genuine SQL semantics under real concurrent load. The committed baseline catches order-of-magnitude regressions that unit tests cannot see.

**Historical live proof receipt (2026-09-12, `docs/planning/k8s-prod-platform.md`):** same script + thresholds vs live on that date: **3VU/30s, 250/250 checks passed, 0 failed, p95 232ms**, no 429s. The 10VU shape was never green on live and the record keeps that caveat: a 1VU/5s smoke crossed p95 on WAN/TLS alone; full 10VU/30s held latency (p95 229ms in that run) and failed 29.7% on HTTP 429 from the live global limiter (300 req/60s, production behaviour; CI disables the limiter). The DoD asks for thresholds, so the green claim sits at the documented 3VU shape with thresholds unweakened. Dec 2026 audit did not re-run live load.

---

### Security Model

| Layer | Mechanism |
|---|---|
| **Authentication** | JWT on login: cookies-only over HTTP (`JWT_TOKEN_LOCATION = ["cookies"]` in `backend/src/app.py`), 15-minute access / 7-day refresh (`resolve_access_expire_minutes` / `resolve_refresh_expire_days` in `backend/src/config/config.py`). Socket.IO handshake accepts a bearer token as the stated exception, with signature, expiry and blocklist checks plus event-time blocklist recheck. |
| **Token revocation** | Blocklist reads fail open for general requests; refresh reuse detection fails closed; socket blocklist recheck denies the event on read failure (`is_token_revoked` in `backend/src/auth/token_blocklist.py`). |
| **Authorization** | Role-based decorators on every protected route (developer, team_lead, admin). A route missing a decorator is intentionally public. |
| **OAuth tokens** | GitHub access tokens stored server-side, encrypted at rest with Fernet (key from env, else derived from app secret). Rotating either key invalidates stored tokens; users re-link. Never exposed to the browser. |
| **OAuth flow** | Server-side callback validates a signed state parameter (10-minute expiry); forged or expired states are rejected, preventing CSRF on the handshake. |
| **Real-time isolation** | Socket.IO rooms per project; server checks membership (admins bypass) before join and re-checks on every emit, so non-members cannot enter and broadcasts stay within their project. Mention pushes use pod-local `connected_users`; persisted rows plus REST refetch cover cross-pod gaps. |
| **Input validation** | Route validators + controller-level checks on all mutation endpoints. |
| **Mutation safety** | SQLAlchemy sessions commit atomically; controller failures trigger rollback. Partial writes do not happen. Socket emits follow the commit (DB-first) and stay at-most-once. |
| **Network** | K8s NetworkPolicy manifests declare default-deny plus explicit allows (LB ranges, Cloud SQL egress). Declared, not enforced on the Sep 2026 capture cluster: Dataplane V2 is absent, so no policy enforcement runs. No public database. |
| **Supply chain** | CD cosign signing + SBOM + SLSA is the blocking gate. Binary Authorization runs `DRYRUN_AUDIT_LOG_ONLY` (audit only). PR images are unattested. |
| **CI/CD credentials** | WIF OIDC federation, roles scoped to this repo. No static keys stored anywhere. |
| **Secrets at rest** | TF creates 6 Secret Manager containers; ESO syncs 7 keys every `5m` (`refreshInterval: 5m`). `SECRET_KEY` sits in the ESO set for bootstrap/session use and stays separate from JWT signing (`JWT_SECRET_KEY`). Values never in git or TF state. |
| **Transport** | Google-managed TLS cert (3 prod domains), HTTPS-only live host. |

**Evidence - app layer:**

- JWT: `backend/src/config/config.py` (`resolve_access_expire_minutes` default 15, `resolve_refresh_expire_days` default 7, `resolve_jwt_secret` fail-closed outside testing) and `backend/src/app.py` (`JWT_TOKEN_LOCATION = ["cookies"]` in `create_app` JWT setup; Secure + SameSite cookie policy follows, with `None` requiring Secure enforced by ValueError). Socket bearer verification and blocklist recheck live in `backend/src/socketio_server.py` (handshake decode helper and per-event recheck helper).
- RBAC: `backend/src/api/middlewares/__init__.py` (`admin_required`, `role_required` hierarchy developer/team_lead/admin); Socket.IO side in `backend/src/socketio_server.py` (`_membership_denied` plus emit re-checks in the task, comment and project handlers).
- Token encryption: `backend/src/auth/encryption.py` (Fernet encrypt/decrypt, env key preferred, deterministic derivation from app secret otherwise).
- OAuth state: `backend/src/api/controllers/github_controller.py` (state stored with user id, 10-minute expiry); forged/expired states rejected.
- Atomicity: SQLAlchemy commit/rollback in controllers; Socket.IO emits are best-effort post-commit (`_safe_emit`, never 500), DB-first with client dedup by id (cap 100) and REST refetch backfill. No sequence IDs or replay.

**Evidence - platform layer (CI identity, runtime identity, secrets, net policy):**

- WIF OIDC: `infra/terraform/modules/iam/github_oidc.tf` (`attribute_condition` scoped to owner `AhmedIkram05` + repo `AhmedIkram05/devsync`; impersonation binding for this repo only; 13 runner CI roles in `google_project_iam_member.cicd`: `container.admin`, `artifactregistry.admin`, `secretmanager.admin`, `monitoring.editor`, `serviceusage.serviceUsageAdmin`, `resourcemanager.projectIamAdmin`, `compute.viewer`, `iam.serviceAccountAdmin`, `iam.workloadIdentityPoolAdmin`, `cloudsql.admin`, `compute.securityAdmin`, `binaryauthorization.admin`, `containeranalysis.admin`); `wif_provider` output in `infra/terraform/outputs.tf`. The later roles landed after early tf-apply 403s; a runner cannot self-grant beyond the binding.
- Runtime identity: `infra/terraform/modules/iam/backend_runner.tf` (GSA `devsync-runner`; Workload Identity binding `serviceAccount:PROJECT.svc.id.goog[devsync/devsync-ksa]`; 4 runtime project roles: `logging.configWriter`, `logging.logWriter`, `monitoring.metricWriter`, `artifactregistry.reader`), plus `secretmanager.secretAccessor` scoped per secret container. KSA `devsync-ksa` annotated to the GSA in `k8s/base/serviceaccount.yaml`; project ID is a deploy-time sed token, never committed.
- Secrets (ESO): TF declares 6 Secret Manager containers (`backend_runner.tf`); ESO carries 7 keys into `devsync-app-secrets` (`DATABASE_URL`, `JWT_SECRET_KEY`, `SECRET_KEY`, `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `FERNET_KEY`, `POSTGRES_PASSWORD` in `k8s/base/externalsecret.yaml`, `refreshInterval: 5m`); store at `k8s/base/clustersecretstore.yaml` (GCP provider, deploy-time project token). Split to state plainly: `SECRET_KEY` is bootstrap/session material in the ESO set, JWT signing uses the distinct `JWT_SECRET_KEY` validated in `resolve_jwt_secret`. Values entered via `scripts/bootstrap-secrets.sh`, never printed, never in git or TF state.
- NetworkPolicy (declared, not enforced): `k8s/base/networkpolicy.yaml` declares default-deny all ingress/egress, node-local DNS `169.254.20.10/32` (without it default-deny kills all resolution), egress `0.0.0.0/0:443` for GitHub API + registry pulls, backend/migrate to backend `:8000`, PG `:5432`, redis `:6379` (frontend has no PG path; only backend reaches redis `:6379`), frontend ingress from GCE LB ranges `130.211.0.0/22` + `35.191.0.0/16`, PG ingress from backend/migrate only, and `k8s/overlays/managed-db/allow-egress-cloudsql.yaml` for backend/migrate to the Cloud SQL PSA range `10.50.40.0/24:5432` (TF value from `infra/terraform/cloudsql.tf`). Doc note: the overlay manifest alignment to the TF CIDR is handled outside this file; the number above is the TF value.
- Honesty note: policies are applied and kubeconform-validated, and the header verdict stays declared, not enforced. The capture cluster predates Dataplane V2, so the kernel-level enforcement path is absent (`docs/planning/k8s-prod-platform.md`). Enabling DPv2 mid-window would recreate the node pool (rejected); the Cloud SQL egress rule already ships so enforcement can turn on without cutting the DB.

<p align="center">
  <img src="assets/images/gcp-secrets.png" width="600" alt="Secret Manager secrets"/>
  <br/><em>Secret Manager (Sep 2026 capture): the demo keys visible at capture. Current shape: TF 6 containers, ESO 7 keys, `refreshInterval: 5m`, with `SECRET_KEY` bootstrap-only beside distinct `JWT_SECRET_KEY`.</em>
</p>

**Why this way:** federation over keys (nothing to leak/rotate/audit); ESO over TF-managed values (values in TF state is the classic leak); per-key accessor grants over project-wide; emit-path re-checks because join-time membership is not sticky proof; fail-open limiter/presence/MQ because an outage must degrade features, never cause a self-outage.

**Proof receipt:** `kubectl get externalsecret -n devsync` shows `SecretSynced`; no secret value appears in `git log -p -- k8s/`.

**API routes follow a consistent prefix pattern:**

- `/api/v1/auth/*` - authentication (public for login/register)
- `/api/v1/projects/*` - project CRUD (role-gated)
- `/api/v1/tasks/*` - task CRUD (role-gated with ownership checks)
- `/api/v1/admin/*` - admin operations (Admin role only)
- `/api/v1/github/*` - GitHub integration (authenticated, role-gated)
- `/api/v1/dashboard/*` - aggregated views (role-aware)
- `/api/v1/reports/*` - report generation (Team Lead+)
- `/api/v1/notifications/*` - user notifications (authenticated)

---

### Observability

**What it is:** a TF-managed 4-tile dashboard, 3 alert policies with explicit filters, JSON logs to stdout, and a documented PodMonitoring placeholder. Infra alerts are decoupled from the k6 app gate - a wedged pod cannot emit its own health metric.

<img src="assets/monitoring-carousel.gif" width="600" alt="Monitoring"/>

<p align="center">
  <img src="assets/images/gcp-dashboard-monitoring.png" width="600" alt="Monitoring dashboard"/>
  <br/><em>TF-managed 4-tile dashboard (Sep 2026 capture): CPU, restarts, BackendDown log panel, error logs.</em>
</p>

<p align="center">
  <img src="assets/images/gcp-monitoring-alerts.png" width="600" alt="Monitoring alert policies"/>
  <br/><em>Alert policies (Sep 2026 capture): BackendDown, RedisDegraded, Cloud SQL storage.</em>
</p>

**Evidence:**

- Dashboard (`infra/terraform/dashboard.tf:39-153`): tile 1 CPU backend/frontend (`:44-89`), tile 2 container restarts (`:90-120`), tile 3 BackendDown log-evidence panel (`:121-136` - `alertChart` cannot render log-based policies, so the tile shows the same signal as logs), tile 4 error logs (`:137-149`). TF-managed: destroyed with the platform; screenshot is the receipt.
- Alert 1 - BackendDown (`infra/terraform/dashboard.tf:12-36`): `condition_matched_log` on `resource.type="k8s_pod"` + namespace devsync + (`BackOff` OR (`Unhealthy` + message `~"eadiness probe failed"`)); email channel at `infra/terraform/dashboard.tf:1-9` (empty `alert_email` = no channels, alert still evaluates); 7-day auto-close + 300s rate limit. The old `k8s_container`/`textPayload` filter matched nothing - crash signals arrive as K8s EVENTS, never container stdout (proven by the canary).
- Alert 2 - RedisDegraded (`infra/terraform/dashboard.tf:163-188`): same proven shape; fires on `Redis unreachable` / `Presence refresh failed` / `Socket emit .* failed` (both `textPayload` and `jsonPayload.message`) - without it the only degradation signal was an unwatched log line.
- Alert 3 - Cloud SQL storage (`infra/terraform/dashboard.tf:193-219`): metric threshold `cloudsql.../disk/bytes_used > 9 GB` on `database_id "...:devsync-db"`, 5m duration - catches the fix-now point on the 10 GB provision long before pressure becomes an outage.
- Logging: `backend/src/logging_config.py:9-23` (`JsonFormatter`: `ts/level/severity/msg/logger/request_id`, stdlib only, no new dep), `backend/src/logging_config.py:40-61` (**stdout**, not stderr - GKE tags every stderr line `ERROR` regardless of severity; `severity` key promotes true severity in Cloud Logging); wired in `create_app`. Gunicorn access + error logs also to stdout (`backend/gunicorn.conf.py`).
- Probes feeding the signals: `k8s/base/backend-deployment.yaml` (`startupProbe` on `/health` owns the boot window; `livenessProbe` on `/health`; `readinessProbe` on `/readyz`; plus `preStop sleep 15` for NEG deregistration lag after SIGTERM). The Sep 2026 canary record notes tighter initial delays rebooted healthy pods mid-boot; current probe paths stay as listed here.
- PodMonitoring: `k8s/base/podmonitoring.yaml:1-10` - intentionally **not** a rendered resource (excluded from `k8s/base/kustomization.yaml:3-23`): the backend serves `/health` but no `/metrics` on `:8000`, so any scrape would fail continuously. Re-add only when `/metrics` ships (intended shape documented in the file).

**Why this way:** infra alerts decoupled from the k6 app gate; dashboard in TF so destroy cleans up; JSON logs so panels filter `severity>=ERROR`; stdout because GKE labels all stderr `ERROR`.

**Proof receipt - BackendDown canary (dated 2026-09-12, `docs/planning/k8s-prod-platform.md`):** patched Deployment `command=[sh,-c,exit 1]` to CrashLoopBackOff (3-4 restarts), old pod stayed Running (no outage window by design). Discovery: the as-written filter could never fire. Fix applied live, applied to `No changes` drift. Firing proof: **alert email received and user-confirmed** (incidents API lagged ~4 min, email closes the box). Restored via `rollout undo`; pod 1/1 Running, `/health` 200.

<p align="center">
  <img src="assets/images/alert-email.png" width="600" alt="BackendDown alert email"/>
  <br/><em>Firing proof (Sep 2026 capture): BackendDown alert email from the 2026-09-12 canary. The slide shows the frontend pod canary that triggered the alert.</em>
</p>

---

## Project Structure

```
DevSync/
├── backend/
│   ├── Dockerfile              # Multi-stage: python:3.15.0-slim-bookworm (digest pinned) + uv build -> libpq5 runtime, non-root devsync; CI/ruff target Python 3.11 (documented skew)
│   ├── entrypoint.sh           # Migrations (unless MIGRATE_ON_BOOT=false) -> optional bootstrap -> gunicorn
│   ├── gunicorn.conf.py        # GeventWebSocketWorker, workers=GUNICORN_WORKERS (2 in k8s), stdout logs, 120s timeout
│   ├── src/
│   │   ├── app.py              # create_app() factory: JWT, CORS, blueprints, middlewares, SocketIO
│   │   ├── wsgi.py             # Gunicorn entry point
│   │   ├── socketio_server.py  # Rooms, presence, MQ fan-out, membership re-checks, _safe_emit
│   │   ├── logging_config.py   # JSON stdout formatter + request-id filter
│   │   ├── api/routes/         # Per-domain register_routes(bp): auth/users/projects/tasks/comments/dashboard/admin/notifications/github/audit/report
│   │   ├── api/controllers/    # Business logic per domain
│   │   ├── api/middlewares/    # RBAC, rate_limiter (Redis + in-memory fail-open), validation, error handler
│   │   ├── auth/               # JWT helpers, RBAC roles, Fernet encryption
│   │   ├── config/             # Env-selected config classes
│   │   ├── db/models/          # 11 models + project_members = 12 tables
│   │   └── services/           # redis_client (lazy, fail-open), GitHub, notifications
│   └── tests/
│       ├── unit/               # 757 tests passed Dec 2026 (local run) incl. limiter Redis contract
│       ├── integration/        # 173 tests collected Dec 2026 (CI runs them vs Postgres service) incl. broadcast smoke + cross-pod receipt (2 inside total)
│       └── perf/               # api-load.js (k6) + baseline.json + check_baseline.py
├── frontend/
│   ├── Dockerfile              # Multi-stage: node:26.13.1-alpine build -> nginx:1.31.8-alpine serve (digest pinned)
│   ├── nginx.conf.template     # /api + /socket.io + /health proxy, /static immutable, SPA fallback, envsubst
│   └── src/
│       ├── pages/              # Landing/Login/Register, BasicDashboard, DeveloperProgress, ProjectDetails, TaskList/TaskDetailsUser, Reports, GitHub*, Admin*
│       ├── components/         # AdminDashboardPanels, GitHubConnectPrompt, GitHubRepoCard, LoadingSpinner, Navbar, Notifications, Pagination, Panel, ProgressBar, ProjectForm, ReportCharts, ReportTable, StatCard, StatusBadge, TaskForm
│       ├── context/            # AuthContext (JWT lifecycle)
│       ├── services/           # API clients per domain
│       └── tests/              # Jest 80 suites / 1020 tests passed Dec 2026; Cypress 17 cases / 6 specs counted Dec 2026
├── k8s/
│   ├── base/                   # Deployments, services, ingress, cert, migrate Job, maintenance CronJob, PG, Redis, frontend+backend HPA, PDBs, NetPol (declared), ESO, quota/limits, SA
│   └── overlays/
│       ├── prod/               # Live host + cert domains + prod DB shape
│       ├── managed-db/         # APPLIED: Cloud SQL wiring, drops in-cluster PG
│       └── pr/                 # Ephemeral: replicas 1, ns pr-<n>, drops ingress/cert/ESO
├── infra/
│   ├── terraform/              # Root (AR, ESO helm, IAM wiring) + modules/gke + modules/iam + dashboard.tf + services.tf
│   └── scripts/                # provision-cloudsql.sh (APIs, PSA, instance, DSN to Secret Manager)
├── .github/workflows/
│   ├── ci.yml                  # Lint, security, pytest, cross-pod, Jest, Cypress, k6, Codecov, kubeconform
│   ├── k8s-cd.yml              # Gate, build+Trivy, sign+SBOM+SLSA, tf-plan/apply, rollout, live verify, collect
│   ├── k8s-pr.yml              # Ephemeral pr-<n>: build, deploy, smoke, sticky comment, GC
│   ├── codeql.yml              # Weekly + per-PR security analysis
│   └── security-weekly.yml     # Scheduled dependency/security sweep
├── docker-compose.yml          # backend + frontend + devsync-redis + devsync-postgres (4 services; service-scoped up for DB-only), urllib healthcheck
├── Makefile                    # up/down/logs/rebuild/shell
├── .env.example                # All required env vars documented
├── pyproject.toml              # Ruff lint config + pytest settings
└── docs/
    ├── deep-dives.md           # This file
    ├── Design.pdf              # Architecture design proposal
    ├── backend/                # swagger.yaml (OpenAPI), rbac.md, models.md, load-testing.md
    ├── planning/               # k8s.md, k8s-prod-platform.md, k8s-phase2-scaling.md, CONTEXT.md, adr/
    └── assets/                 # Carousels (gke, infra, workflows, tests, monitoring, dev/tl/admin) + images/
```

---

## Costs

**What it is:** Standard-cluster standing cost with a calendar teardown and a console budget as the backstop; per-run workflow costs. (The pipeline is permanent repo code; the env is the temporary part.)

**Evidence:**

- Standing **~$4-5/day** - zonal control-plane `$0.10/hr` (`docs/planning/k8s-prod-platform.md:315-316`; plan table at `docs/planning/k8s-prod-platform.md:207-222`). The Phase 1 estimate was $1-3/day (Autopilot assumption); Standard bills the control plane, Autopilot's is free - honest math after the change.
- Backstop: one-time console budget **$50/mo at 50/80/100%** (Billing to Budgets and alerts - the budget API rejects scripted creation; `docs/planning/k8s.md:46`, `docs/planning/k8s-prod-platform.md:406-410`). No automation enforces the teardown date; the calendared entry + billing alerts are the entire cost control (accepted, recorded).
- Push-deploy run **~$0.40-1.00/run**; per-PR namespace run **~$0.05-0.20/run** (no Ingress/certs, port-forward smoke, shares the standing cluster, GC on close); AR storage + egress <$1/mo; cosign/SBOM/SLSA $0 (CI-only inside existing runners); managed cert + A-record $0; Secret Manager TF 6 containers / ESO 7 keys $0 (free tier); Phase-2 Cloud SQL window actuals recorded at apply time (`docs/planning/k8s-prod-platform.md:207-222`, `docs/planning/k8s-phase2-scaling.md:85-87`).
- Teardown (hand-run): `gcloud sql instances delete devsync-db` (deletion protection off by design) to `terraform destroy -target=module.gke` to Namecheap A-record re-point/removal to secrets cleanup (`docs/planning/k8s.md:46`).

**Why this way:** temporarily standing (not permanently, not windowed) - the URL stays live for the whole standing period so evidence accumulates; the pipeline outlives every env it creates.

---

## Trade-offs / ADRs

| Decision | Alternative | Why |
|---|---|---|
| Standard vs Autopilot | Autopilot (no node mgmt) | Real drain/upgrade path plus clean PDB semantics; drain-denied proof needs Standard (`infra/terraform/modules/gke/main.tf`, `enable_autopilot` unset) |
| Zonal `us-central1-a` vs regional | Regional (HA control plane) | Both regional creates died in `us-central1-f` stockout; `-a` had proven capacity; single-zone control plane accepted for a standing window (`infra/terraform/modules/gke/main.tf`) |
| Managed-db private IP direct, no proxy sidecar | Auth Proxy sidecar / public IP | Private IP through VPC peering + `sslmode=require` needs no sidecar; proxy enters only if public-IP or IAM-DB-auth is ever needed (`k8s/overlays/managed-db/patch-database-url.yaml`) |
| Redis MQ, no session affinity | Sticky sessions / ingress affinity from day one | WS is persistent TCP; MQ fans out regardless of pod; affinity must earn its way via a forced-polling test (`docs/planning/adr/0002-phase2-mq-only-no-affinity.md`) |
| ESO from Secret Manager | TF-managed values / in-git secrets | Values in TF state is the classic leak; ESO keeps them in Secret Manager with `refreshInterval: 5m` over 7 keys (`k8s/base/externalsecret.yaml`) |
| GCE Ingress vs NGINX ingress | nginx-ingress + cookie affinity / cert-manager | Zero-controller path with managed certs; named fallback only if polling breaks (ADR 0002) |
| HPA both tiers (frontend 2-6, backend 2-4, CPU 60%) | Frontend-only HPA, backend fixed | Both tiers autoscale on CPU 60 (`k8s/base/horizontalpodautoscaler.yaml`); backend steady state stays 2 to match the CD verify wait |
| PDB `maxUnavailable: 1` (both tiers) | Zero unavailable allowed | At `replicas: 2` one eviction proceeds; the single-replica PR overlay can still drain (`k8s/base/poddisruptionbudget.yaml`) |
| General limiter fail-open; credential routes fail-closed | Fail-closed everywhere / fail-open everywhere | General traffic degrades limits on Redis outage and never self-outages; credential routes deny on Redis loss (5/60, refresh 10/60). Kill-switch caveat: `RATE_LIMIT_REQUESTS_PER_WINDOW=0` disables even fail-closed limits and stays CI-perf-only (`rate_limiter.py`, `redis_client.py`) |
| Stored-key cosign `v3.1.3`, SBOM `--type custom` | Keyless OIDC + `--type spdx` | Keyless hung with no local token; `--type spdx` bundle path fails deterministically vs AR, same SPDX payload, verifiable attestations (`.github/workflows/k8s-cd.yml` sign jobs). BinaryAuth stays audit-only (`DRYRUN_AUDIT_LOG_ONLY`); CD cosign/SLSA blocks, PR images stay unattested |
| 3VU live k6, 10VU CI k6 | One shape everywhere | 10VU cannot run green on live by construction (WAN + active 300/window throttle vs localhost + disabled throttle); thresholds identical, shapes documented (`docs/planning/k8s-prod-platform.md`, dated Sep 2026 receipt) |
| Single-replica Redis, emptyDir | Memorystore / persistent Redis | Contents are reconstructible transit; standing managed Redis on expiring credits for zero users is poor spend; upgrade is a ConfigMap value (`k8s/base/redis.yaml`) |
| Migrate Job, `MIGRATE_ON_BOOT=false` | Entrypoint migrates every boot | Entry race past one replica; Job runs once, ordered before rollout (`k8s/base/migrate-job.yaml`) |
| In-cluster PG rendered for dev/PR, managed for prod | Managed everywhere | Throwaway rendering stays cheap; PR namespaces share one external database via `PR_DATABASE_URL` (no per-PR isolation) while the in-cluster StatefulSet still renders (`k8s/overlays/pr/kustomization.yaml`, `k8s/base/postgres.yaml`) |
| Compose DB for local dev | Managed DB for local dev | Local data is throwaway; compose services (backend, frontend, `devsync-redis`, `devsync-postgres`) + urllib healthcheck cost $0 (`docker-compose.yml`) |
| Flask (factory + blueprints) kept | Rewrite on FastAPI | The factory/blueprint/decorator shape already carries the domain; a rewrite buys typing at the cost of re-proving every gate above |
| Vite migration completed (Nov 2026) | Stay on the old CRA toolchain | React 19.3.1 + Vite 8.3.8 + Jest 30.5.2 + Cypress 16.3.0 in `frontend/package.json`; Dec 2026 Jest run passed 1020 tests across 80 suites, and Cypress cases were counted at 17 across 6 specs (CI executes them). The CRA toolchain is gone |
| envsubst runtime upstream | Baked-per-env images | One image for compose, PR, and prod; only env vars change (`frontend/Dockerfile`, `frontend/nginx.conf.template`) |
| Rolling updates (`maxUnavailable: 0`) | Recreate | Service never fully goes down; old pods drain while new ones warm (`k8s/base/backend-deployment.yaml`) |
