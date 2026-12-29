# <div align="center"><img src="https://github.com/user-attachments/assets/4ecd546b-ad7c-4c1d-bee4-e06518c41ec8" width="100"/> </br>open-dpp — Local Setup & Deployment Guide</div>

> **Version:** `6.1.1` &nbsp;|&nbsp; **License:** `LGPL-3.0-only` &nbsp;|&nbsp; **Architecture Docs:** [`README-DETAIL.md`](./README-DETAIL.md)

This guide covers **local setup**, **Docker / Compose**, the **environment variable reference**, and step-by-step cloud deployment guides for **Render + MongoDB Atlas** and **Cloudflare Containers + MongoDB Atlas**.

> For system architecture, DDD patterns, AAS modeling, backend module catalog, frontend structure, and testing/CI details, see [`README-DETAIL.md`](./README-DETAIL.md).

---

## Table of Contents

1. [Local Setup & Development](#1-local-setup--development)
   - 1.1 [One-Command Local Tryout (Docker Compose)](#11-one-command-local-tryout-docker-compose)
   - 1.2 [Local Development Setup (Hot Reload)](#12-local-development-setup-hot-reload)
   - 1.3 [Common Developer Commands](#13-common-developer-commands)
   - 1.4 [Docker & Compose Architecture](#14-docker--compose-architecture)
2. [Environment & Configuration Reference](#2-environment--configuration-reference)
3. [Production Backing Service Requirements](#3-production-backing-service-requirements)
4. [Deploying to Render with MongoDB Atlas](#4-deploying-to-render-with-mongodb-atlas)
   - 4.1 [Deployment Architecture](#41-deployment-architecture)
   - 4.2 [Prerequisites & External Service Requirements](#42-prerequisites--external-service-requirements)
   - 4.3 [Step 1: Set Up MongoDB Atlas](#43-step-1-set-up-mongodb-atlas)
   - 4.4 [Step 2: Set Up S3-Compatible Object Storage](#44-step-2-set-up-s3-compatible-object-storage)
   - 4.5 [Step 3: Set Up SMTP Email Delivery](#45-step-3-set-up-smtp-email-delivery)
   - 4.6 [Step 4: Generate Secrets](#46-step-4-generate-secrets)
   - 4.7 [Step 5: Create the Render Web Service from GitHub](#47-step-5-create-the-render-web-service-from-github)
   - 4.8 [Step 6: Configure Environment Variables on Render](#48-step-6-configure-environment-variables-on-render)
   - 4.9 [Step 7: Two-Pass `OPEN_DPP_URL` Setup & First Deploy](#49-step-7-two-pass-open_dpp_url-setup--first-deploy)
   - 4.10 [Step 8: Post-Deploy Verification Checklist](#410-step-8-post-deploy-verification-checklist)
   - 4.11 [Optional: Declarative `render.yaml` Blueprint Snippet](#411-optional-declarative-renderyaml-blueprint-snippet)
   - 4.12 [Troubleshooting Common Render & Atlas Issues](#412-troubleshooting-common-render--atlas-issues)
5. [Deploying to Cloudflare with MongoDB Atlas](#5-deploying-to-cloudflare-with-mongodb-atlas)
   - 5.1 [Can I Use Docker Containers on Cloudflare?](#51-can-i-use-docker-containers-on-cloudflare)
   - 5.2 [Deployment Architecture](#52-deployment-architecture)
   - 5.3 [Prerequisites, Instance Types & Pricing](#53-prerequisites-instance-types--pricing)
   - 5.4 [Step 1: Set Up MongoDB Atlas](#54-step-1-set-up-mongodb-atlas)
   - 5.5 [Step 2: Set Up Cloudflare R2 (Native S3 Storage)](#55-step-2-set-up-cloudflare-r2-native-s3-storage)
   - 5.6 [Step 3: Set Up SMTP Email Delivery](#56-step-3-set-up-smtp-email-delivery)
   - 5.7 [Step 4: Add the Cloudflare Containers Wrapper (`wrangler.jsonc` & Worker)](#57-step-4-add-the-cloudflare-containers-wrapper-wranglerjsonc--worker)
   - 5.8 [Step 5: Configure Non-Secret Vars & Encrypted Secrets](#58-step-5-configure-non-secret-vars--encrypted-secrets)
   - 5.9 [Step 6: Connect GitHub via Cloudflare Workers Builds (or GitHub Actions)](#59-step-6-connect-github-via-cloudflare-workers-builds-or-github-actions)
   - 5.10 [Step 7: Two-Pass `OPEN_DPP_URL` Setup & Custom Domain](#510-step-7-two-pass-open_dpp_url-setup--custom-domain)
   - 5.11 [Step 8: Post-Deploy Verification Checklist](#511-step-8-post-deploy-verification-checklist)
   - 5.12 [Platform Comparison: Render vs. Cloudflare Containers vs. Hybrid](#512-platform-comparison-render-vs-cloudflare-containers-vs-hybrid)
   - 5.13 [Troubleshooting Common Cloudflare & Atlas Issues](#513-troubleshooting-common-cloudflare--atlas-issues)
6. [Additional Resources](#6-additional-resources)

---

## 1. Local Setup & Development

### 1.1 One-Command Local Tryout (Docker Compose)

To run the prebuilt full stack locally without installing Node.js or pnpm:

```bash
# Option A: Standalone installer (downloads docker-compose.yml & .env.example)
curl -fsSL https://install.open-dpp.de | bash

# Option B: From a cloned repository
./scripts/setup.sh
```
### Option A — Standalone installer
Downloads and executes the installer script directly.
Intended for a machine without an open-dpp repository checkout.
Creates docker-compose.yml, .env.example, .env, and starts the Docker stack.
The curl | bash pattern executes remote code immediately, so it requires trust in the installer URL.

### Option B — Cloned repository
Runs the setup script already present in a cloned open-dpp repository.
Better for development because you have the source code, scripts, and Compose configuration locally.
If required files are absent, setup.sh downloads docker-compose.yml and .env.example; otherwise it uses the checked-in versions.

`scripts/setup.sh` is idempotent: it checks for Docker & OpenSSL, generates random secrets (`OPEN_DPP_AUTH_SECRET`, `OPEN_DPP_S3_SECRET_KEY`) into `.env` on first run, pulls images, and runs `docker compose up -d`.

Idempotent means running scripts/setup.sh multiple times has the same final result as running it once.

### After running setup.sh how to shutdown and restart again
From the directory containing docker-compose.yml, shut the app down. This stops and removes the containers, but keeps their data volumes. Don’t add -v unless you intend to delete the stored data.
```bash
docker compose down
```
After restarting your computer, make sure Docker is running, return to that same directory, and start the app again:
```bash
docker compose up -d
```



| Service | Local URL | Purpose |
| :--- | :--- | :--- |
| **open-dpp App** | <http://localhost:3000> | NestJS API + Vue 3 SPA |
| **Mailpit Web UI** | <http://localhost:8025> | Captures outgoing verification/invite emails |
| **RustFS Console** | <http://localhost:9001> | S3-compatible object storage UI (log in with S3 keys from `.env`) |

> AI chat requires setting a real `OPEN_DPP_MISTRAL_API_KEY` in `.env`. Uploads are unscanned locally unless `OPEN_DPP_CLAMAV_URL` is configured.

### 1.2 Local Development Setup (Hot Reload)

#### Prerequisites

- **Node.js** `24+` (Docker builds with `node:25-slim`)
- **pnpm** `11.26.0` (see `packageManager` in root `package.json`)
- **Docker** with Docker Compose plugin (for MongoDB replica set, RustFS, and Mailpit)
- **OpenSSL** (to generate the MongoDB replica-set keyfile)

#### Steps

1. **Install workspace dependencies**:

   ```bash
   pnpm install
   ```

2. **Create `.env.dev`** from the example template and fill in local secrets:

   ```bash
   cp .env.dev.example .env.dev
   ```

3. **Generate the MongoDB replica-set keyfile** (required by `docker-compose.dev.yml`, gitignored):

   ```bash
   openssl rand -base64 756 > docker/mongo_keyfile
   chmod 0400 docker/mongo_keyfile
   # On Linux, ensure container uid 999 owns the file:
   sudo chown 999:999 docker/mongo_keyfile
   ```

4. **Start backing infrastructure** (MongoDB `rs0` replica set, RustFS + bucket init, Mailpit):

   ```bash
   make dev
   ```

5. **Run backend and frontend with hot reload** (injected via `@dotenvx/dotenvx` from `.env.dev` + `.env`):

   ```bash
   pnpm run dev
   ```

   - Backend (`apps/main`) listens on **`http://localhost:3000`** and reverse-proxies all non-`/api` and non-`/gs1/v1` requests (including WebSocket HMR upgrades) to Vite.
   - Frontend (`apps/client`) runs on **`http://localhost:5173`**.
   - Open **`http://localhost:3000`** in your browser.

### 1.3 Common Developer Commands

```bash
# Development
make dev                          # start MongoDB rs0, RustFS, Mailpit
make full                         # start example docker-compose.yml stack
pnpm run dev                      # start backend (3000) + frontend (5173) via Turborepo
pnpm run dev:main                 # backend only

# Builds & Type checks
pnpm run build                    # all packages & apps
pnpm run build:main               # backend only
pnpm run build:docs               # VitePress docs

# OpenAPI Export (offline)
pnpm --filter @open-dpp/main export-api-doc

# Linting & Formatting
pnpm run lint                     # oxlint
pnpm run lint:fix                 # oxlint --fix
pnpm run format:check             # oxfmt --check .
pnpm run format                   # oxfmt --write .

# Code generation
pnpm run gen:gs1                  # regenerates GS1 AI tables in packages/dto

# Tests (start test infra first with: make test)
pnpm run test                     # all unit/integration tests
pnpm run test:main                # backend Jest (MongoMemoryReplSet)
pnpm run test:client              # frontend Vitest
pnpm run test:api-client          # API client tests
pnpm run test:e2e                 # Playwright E2E (UI mode: test:e2e:ui)

# Single test execution
cd apps/main && NODE_OPTIONS=--experimental-vm-modules pnpm exec jest path/to/file.spec.ts
cd apps/client && pnpm exec vitest run src/path/to/file.spec.ts
```

### 1.4 Docker & Compose Architecture

#### Multi-Stage Production `Dockerfile`

1. **Stage `build` (`node:25-slim`)**: Installs `pnpm@latest-11`, copies workspace manifests, installs dependencies with `--frozen-lockfile` + BuildKit cache mount (`/pnpm/store`), runs `pnpm build`, and produces a pruned production bundle via `pnpm deploy --filter=@open-dpp/main --prod ./prod/main`.
2. **Stage `production` (`node:25-slim`)**: Copies backend `dist/`, `package.json` (version fallback if `APP_VERSION` build arg is empty), `apps/main/public`, pruned `node_modules`, frontend `apps/client/dist` into `/app/dist/client/dist`, and `docker/startup.sh`. Sets `NODE_ENV=production` and exposes port `3000`.

#### Startup Entrypoint (`docker/startup.sh`)

Validates `OPEN_DPP_URL`, `OPEN_DPP_FRONTEND_ROOT`, and `OPEN_DPP_BACKEND_MAIN`, writes runtime `${OPEN_DPP_FRONTEND_ROOT}/config.json` containing `{ "API_URL": "${OPEN_DPP_URL}/api" }`, then launches `node "${OPEN_DPP_BACKEND_MAIN}"`. This lets a **single immutable Docker image** serve any domain.

#### Compose Stacks

| Service | `docker-compose.yml` (Example Full Stack) | `docker-compose.dev.yml` (Local Dev Backing Services) |
| :--- | :--- | :--- |
| App | `ghcr.io/open-dpp/open-dpp:${VERSION:-latest}` (port `3000`) | Run on host via `pnpm run dev` |
| MongoDB | `mongo:7.0` (`--replSet rs0`, auto-initiated via healthcheck) | `mongo:7` (`--replSet rs0`, `--keyFile /etc/mongo/mongo_keyfile`, auth enabled, `mongo-init` container) |
| Object Storage | `rustfs/rustfs:1.0.0-rc.6` + `rustfs-init` (`rustfs/rc:v0.1.36`) creating versioned buckets (console on `9001`) | Same RustFS + `rustfs-init`, also exposing S3 API port (`${OPEN_DPP_S3_PORT}:9000`) |
| Email | `axllent/mailpit:latest` (UI on `8025`) | Same + SMTP exposed on `8026:1025` with configurable auth |

> **Why RustFS?** Both Compose files note that **RustFS** (`Apache-2.0`, single multi-arch container with object versioning and `/health/ready`) replaced MinIO after MinIO's community edition was archived and images were removed from Docker Hub in 2025.

> [!WARNING]
> `docker-compose.yml` is for **local evaluation only**. It lacks database authentication hardening, TLS termination, and production backup/monitoring practices.

---

## 2. Environment & Configuration Reference

Derived directly from `packages/env/src/env.ts` (`envSchema`). Variables marked **Required** cause startup validation failure if missing.

### Common & Server

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `NODE_ENV` | No | — | Runtime mode (`production` disables Vite proxy & enables Better Auth rate limiting) |
| `OPEN_DPP_PORT` | No | `3000` | HTTP port (`0–65535`) — also used by the internal MCP loopback client |
| `OPEN_DPP_URL` | **Yes** | — | Bare origin URL (no path/query/fragment); used as Better Auth `baseURL`, trusted origin, and OAuth issuer base |
| `OPEN_DPP_PERMALINK_BASE_URL` | No | — | Default base URL for generated permalinks |
| `OPEN_DPP_LOG_FORMAT` | No | `"plain"` | `"plain"` or `"json"` structured console logging |
| `OPEN_DPP_INSTANCE_BRANDING` | No | — | Path to custom instance branding file inside container |
| `OPEN_DPP_BUILD_API_DOC` | No | `false` | Mount Swagger UI at `/api` and JSON spec at `/api.json` |
| `OPEN_DPP_JSON_LIMIT_DEFAULT` | No | `"10mb"` | JSON body limit for standard endpoints |
| `OPEN_DPP_JSON_LIMIT_INTEGRATION` | No | `"50mb"` | JSON body limit for `/integration/*` endpoints |

### MongoDB (Replica Set Required)

Provide **either** `OPEN_DPP_MONGODB_URI` **or** all four of `HOST`, `PORT`, `USER`, `PASSWORD`:

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `OPEN_DPP_MONGODB_URI` | Conditional | — | Full MongoDB connection URI (include DB name in path when used in production) |
| `OPEN_DPP_MONGODB_HOST` | Conditional | — | Hostname (`localhost`/`127.0.0.1` enables `directConnection`) |
| `OPEN_DPP_MONGODB_PORT` | Conditional | — | Port (`0–65535`) |
| `OPEN_DPP_MONGODB_USER` | Conditional | — | Username |
| `OPEN_DPP_MONGODB_PASSWORD` | Conditional | — | Password |
| `OPEN_DPP_MONGODB_DATABASE` | No | `"management"` | Database name (ignored when `OPEN_DPP_MONGODB_URI` is set in production; overridden to `test-<uuid>` in `NODE_ENV=test`) |

### Object Storage (S3 / R2 / RustFS) & Virus Scanning

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `OPEN_DPP_S3_ENDPOINT` | **Yes** | — | S3/R2/RustFS host without `https://` prefix |
| `OPEN_DPP_S3_PORT` | **Yes** | — | S3 API port (`443` for cloud endpoints, `9000` for local RustFS) |
| `OPEN_DPP_S3_SSL` | **Yes** | — | `"true"` or `"false"` (strict boolean string) |
| `OPEN_DPP_S3_ACCESS_KEY` | **Yes** | — | Access key |
| `OPEN_DPP_S3_SECRET_KEY` | **Yes** | — | Secret key |
| `OPEN_DPP_S3_DEFAULT_BUCKET` | No | `"open-dpp"` | Bucket for passport/media files (`.env.example` sets `"dpp"`) |
| `OPEN_DPP_S3_PROFILE_PICTURE_BUCKET` | No | `"open-dpp-profile-pictures"` | Bucket for org/profile pictures (`.env.example` sets `"profile-pictures"`) |
| `OPEN_DPP_CLAMAV_URL` | No | — | Full HTTP(S) URL incl. port for ClamAV REST service; empty/unset disables virus scanning |

### AI

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `OPEN_DPP_MISTRAL_API_KEY` | No | — | Mistral AI API key (optional at boot in `env.ts`; needed to use AI passport chat) |

### Mail (SMTP / Mailpit)

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `OPEN_DPP_MAIL_HOST` | **Yes** | — | SMTP host |
| `OPEN_DPP_MAIL_PORT` | **Yes** | — | SMTP port (use `587` STARTTLS in production; see note below) |
| `OPEN_DPP_MAIL_USER` | **Yes** | — | SMTP username |
| `OPEN_DPP_MAIL_PASSWORD` | **Yes** | — | SMTP password |
| `OPEN_DPP_MAIL_SENDER_ADDRESS` | **Yes** | — | Sender address |
| `OPEN_DPP_MAIL_MAILPIT_SMTP_AUTH` | No | — | Dev Mailpit `user:pass` |
| `OPEN_DPP_MAIL_MAILPIT_SMTP_ALLOW_INSECURE` | No | — | Dev Mailpit insecure auth toggle |

### Auth, Admin Seed, Cloud SSO & OAuth Provider

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `OPEN_DPP_AUTH_SECRET` | **Yes** | — | Better Auth signing/encryption secret |
| `OPEN_DPP_AUTH_ADMIN_USERNAME` | Pair* | — | One-time bootstrap admin email (provide with password) |
| `OPEN_DPP_AUTH_ADMIN_PASSWORD` | Pair* | — | One-time bootstrap admin password (skipped if any admin exists) |
| `OPEN_DPP_AUTH_CLOUD_ENABLED` | No | `false` | Enable external OIDC cloud auth provider |
| `OPEN_DPP_AUTH_CLOUD_PROVIDER` / `CLIENT_ID` / `CLIENT_SECRET` / `DISCOVERY_URL` | If cloud on | — | All four required when `OPEN_DPP_AUTH_CLOUD_ENABLED=true` |
| `OPEN_DPP_OAUTH_PROVIDER_ENABLED` | No | `false` | Enable open-dpp as OAuth/OIDC IdP for one Trusted Client (`OPEN_DPP_URL` must be HTTPS or loopback) |
| `OPEN_DPP_OAUTH_PROVIDER_CLIENT_ID` / `CLIENT_SECRET` / `REDIRECT_URIS` / `CLIENT_NAME` | If OAuth on | — | Trusted Client credentials & metadata (ignored when disabled) |

### Instance Settings & Policy Defaults

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `OPEN_DPP_INSTANCE_SIGNUP_ENABLED` | No | — | Locks public signup setting (admin UI cannot override) |
| `OPEN_DPP_INSTANCE_ORGANIZATION_CREATION_ENABLED` | No | — | Locks org creation setting (admin UI cannot override) |
| `OPEN_DPP_DEFAULT_MODEL_CREATE_CAP` | No | `0` | Default `PASSPORT_CREATE_LIMIT` (`0` = unlimited) |
| `OPEN_DPP_DEFAULT_AI_TOKEN_QUOTA` | No | `0` | Default monthly `AI_TOKEN_QUOTA` (`0` = unlimited) |
| `OPEN_DPP_DEFAULT_MEDIA_STORAGE_CAP` | No | `0` | Default `MEDIA_STORAGE_LIMIT` in MB (`0` = unlimited) |
| `OPEN_DPP_DEFAULT_ORGANIZATION_MEMBER_CAP` | No | `0` | Default `ORGANIZATION_MEMBER_LIMIT` (`0` = unlimited) |

---

## 3. Production Backing Service Requirements

Regardless of hosting platform (Render, Cloudflare Containers, or your own VPS), every production deployment of **open-dpp** validates and requires:

| Service | Mandatory? | Critical Implementation Details |
| :--- | :--- | :--- |
| **MongoDB Replica Set** | **Yes** | Multi-document transactions require a replica set (standalone MongoDB fails). Atlas M0+ clusters are replica sets by default. Always put the DB name inside `OPEN_DPP_MONGODB_URI` (`generateMongoConfig` ignores `OPEN_DPP_MONGODB_DATABASE` when URI is set in production). |
| **S3-Compatible Storage** | **Yes** | Both private buckets (`OPEN_DPP_S3_DEFAULT_BUCKET` & `OPEN_DPP_S3_PROFILE_PICTURE_BUCKET`) **must exist beforehand** — the app never creates them. No public-read policy needed (backend proxies downloads). `MediaService` hardcodes `region: "nbg1"` on the `minio` JS client SDK. |
| **SMTP Server** | **Yes** | Use **port `587` (STARTTLS)** — most clouds block port `25`, and `EmailService.setupTransporter()` does not pass `secure: true` for port `465` implicit TLS. |
| **Mistral AI API** | Optional | Required only when enabling per-org AI chat (`OPEN_DPP_MISTRAL_API_KEY`). |
| **ClamAV REST** | Optional | When unset, uploads are accepted unscanned with a startup warning. Plan ~1–2 GB RAM if deployed. |

> [!TIP]
> **Single-instance constraint**: Run `1` application instance unless you add external state coordination. Better Auth rate limits are in-process, Socket.IO (`ChatGateway`) has no Redis adapter, and the AI agent uses an in-container loopback MCP SSE connection (`http://localhost:${OPEN_DPP_PORT}/api/v2/sse`).

---

## 4. Deploying to Render with MongoDB Atlas

This step-by-step guide deploys **open-dpp** directly from a **GitHub** repository as a **Docker Web Service** on **[Render](https://www.render.com)** connected to **[MongoDB Atlas](https://cloud.mongodb.com/v2)**.

> [!WARNING]
> open-dpp validates **all** MongoDB, S3, SMTP, and Auth variables on boot (`packages/env/src/env.ts`). The container **will exit immediately** if any required S3 or SMTP variable is missing — even if you only intend to evaluate the UI. Provision MongoDB Atlas, S3 storage, and SMTP **before** triggering the final deploy.

### 4.1 Deployment Architecture

```mermaid
flowchart LR
    GH["GitHub Repository\n(branch: main)"] -->|Auto-Deploy on Push| Build["Render Docker Build\n(./Dockerfile multi-stage)"]
    Build --> Web["Render Web Service\nopen-dpp Container\nPORT=3000 & OPEN_DPP_PORT=3000\nHealth: /api/v2/status"]

    Web -->|TLS mongodb+srv://\nReplica Set Txns| Atlas[("MongoDB Atlas\ncloud.mongodb.com/v2\n(M0+ Replica Set)")]
    Web -->|HTTPS Port 443\nS3 API (SSL=true)| S3[("S3-Compatible Storage\nHetzner / Cloudflare R2 / AWS S3\n2 private buckets")]
    Web -->|STARTTLS Port 587\nSMTP Auth| SMTP["SMTP Provider\n(Brevo / Resend / Mailgun)"]
    Web -.->|Optional HTTPS| Mistral["Mistral AI API\n(OPEN_DPP_MISTRAL_API_KEY)"]
    Web -.->|Optional HTTP| ClamAV["ClamAV REST Service\n(OPEN_DPP_CLAMAV_URL)"]

    Users["Users / API Clients /\nGS1 Scanners"] -->|HTTPS 443 + WSS| Web
```

### 4.2 Prerequisites & External Service Requirements

| Requirement | Notes |
| :--- | :--- |
| **GitHub account & repo** | Your repository (or fork of `open-dpp/open-dpp`) containing the root [`Dockerfile`](./Dockerfile) and [`docker/startup.sh`](./docker/startup.sh). |
| **Render account** | Free tier sleeps after inactivity and has only 512 MB RAM (tight for NestJS + Sharp + LangChain + Docker build). **Recommended:** **Standard (2 GB RAM)**, or at least **Starter** (always-on) for small tests. Keep **Instance Count = `1`**. |
| **MongoDB Atlas account** | [cloud.mongodb.com/v2](https://cloud.mongodb.com/v2). Even the **M0 Free** tier is a replica set, so multi-document transactions work out of the box. |
| **S3-compatible object storage** | **Required.** Render has no built-in S3 service. Examples: Hetzner Object Storage, Cloudflare R2, AWS S3, Backblaze B2, or a self-hosted RustFS instance. |
| **SMTP email provider** | **Required.** Render blocks outbound SMTP port `25`. Use **port `587` (STARTTLS)** with providers like Brevo, Resend SMTP, Postmark, or Mailgun. |
| **Mistral AI API key** | *Optional* at runtime (`packages/env/src/env.ts` marks `OPEN_DPP_MISTRAL_API_KEY` optional; needed only when enabling AI passport chat). |
| **ClamAV REST scanner** | *Optional.* When unset, file uploads are accepted unscanned and a startup warning is logged. Requires ~1–2 GB RAM if deployed separately. |

### 4.3 Step 1: Set Up MongoDB Atlas

1. Log in to **[MongoDB Atlas](https://cloud.mongodb.com/v2)** and create or select a **Project**.
2. Click **Create → Cluster** and provision a cluster (an **M0 Free** cluster works for testing; **M10+** is recommended for production backups and dedicated throughput).
   - Pick the Atlas cloud region **closest to your Render service region** (for example, both in Frankfurt/EU Central) to keep transaction latency low.
3. Under **Security → Database Access**, click **Add New Database User**:
   - Choose **Password** authentication.
   - Give the user a dedicated username (e.g., `open_dpp_app`) and a strong password.
   - Assign **Built-in Role**: `Read and write to any database` (or restrict to `open-dpp` with `readWrite`).
4. Under **Security → Network Access**, click **Add IP Address**:
   - **Production (recommended):** Copy your Render service's **Outbound IP Addresses** from the Render Dashboard (**Connect → Outbound**) after creating the service in Step 5 and add each IP here.
   - **Quick initial setup / free tier:** You may temporarily select **Allow Access from Anywhere (`0.0.0.0/0`)** with a strong password, then tighten it once you have static outbound IPs.
5. Under **Deployment → Database**, click **Connect → Drivers → Node.js** and copy your `mongodb+srv://` URI.
6. **Add the database name explicitly** in the URI path before the `?` query string:

   ```text
   mongodb+srv://open_dpp_app:<URL_ENCODED_PASSWORD>@<cluster>.mongodb.net/open-dpp?retryWrites=true&w=majority&appName=<cluster>
   ```

> [!CAUTION]
> - **URL-encode special characters** in the password (`@` → `%40`, `:` → `%3A`, `/` → `%2F`, `#` → `%23`, `%` → `%25`).
> - When `OPEN_DPP_MONGODB_URI` is set in production, `generateMongoConfig` (`apps/main/src/database/config.ts`) **ignores** `OPEN_DPP_MONGODB_DATABASE`. Always include `/open-dpp` (or your chosen DB name) inside the URI path.

### 4.4 Step 2: Set Up S3-Compatible Object Storage

1. Create **two private buckets** *before* deploying:
   - `open-dpp` (matches `OPEN_DPP_S3_DEFAULT_BUCKET`)
   - `open-dpp-profile-pictures` (matches `OPEN_DPP_S3_PROFILE_PICTURE_BUCKET`)
2. Create an **Access Key** and **Secret Key** with object read, write, and delete permissions on both buckets.
3. Note your provider's endpoint values (do **not** include `https://` in `OPEN_DPP_S3_ENDPOINT`):

| Provider | `OPEN_DPP_S3_ENDPOINT` | `OPEN_DPP_S3_PORT` | `OPEN_DPP_S3_SSL` | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Hetzner Object Storage** | `nbg1.your-objectstorage.com` | `443` | `"true"` | Best match: `MediaService` hardcodes `region: "nbg1"`. |
| **Cloudflare R2** | `<account-id>.r2.cloudflarestorage.com` | `443` | `"true"` | Accepts arbitrary signing region; S3 API credentials created under **R2 → Manage R2 API Tokens**. |
| **AWS S3** | `s3.<region>.amazonaws.com` | `443` | `"true"` | Verify signing compatibility with hardcoded `region: "nbg1"` in `MediaService`. |

### 4.5 Step 3: Set Up SMTP Email Delivery

1. Sign up for an SMTP provider (e.g., **Brevo**, **Resend**, **Postmark**, or **Mailgun**) and verify your sender domain/address.
2. Gather the SMTP credentials using **port `587` (STARTTLS)**:

| Variable | Example (Brevo) | Example (Resend SMTP) |
| :--- | :--- | :--- |
| `OPEN_DPP_MAIL_HOST` | `smtp-relay.brevo.com` | `smtp.resend.com` |
| `OPEN_DPP_MAIL_PORT` | `587` | `587` |
| `OPEN_DPP_MAIL_USER` | `<brevo-smtp-login>` | `resend` |
| `OPEN_DPP_MAIL_PASSWORD` | `<brevo-smtp-key>` | `<resend-api-key>` |
| `OPEN_DPP_MAIL_SENDER_ADDRESS` | `no-reply@yourdomain.com` | `no-reply@yourdomain.com` |

> [!WARNING]
> Use **port `587`**, not `25` or `465`. Render blocks outbound port `25`, and `EmailService.setupTransporter()` does not set `secure: true` explicitly for port `465` implicit TLS.

### 4.6 Step 4: Generate Secrets

```bash
openssl rand -hex 32
```

Save this value for `OPEN_DPP_AUTH_SECRET`.

> [!CAUTION]
> **Do not rotate `OPEN_DPP_AUTH_SECRET` casually** after enabling the OAuth Provider: `jwks` private keys in MongoDB are encrypted with it.

Also decide your initial **one-time bootstrap admin** credentials (`OPEN_DPP_AUTH_ADMIN_USERNAME` and `OPEN_DPP_AUTH_ADMIN_PASSWORD`).

### 4.7 Step 5: Create the Render Web Service from GitHub

1. Sign in to **[Render](https://www.render.com)** and click **New → Web Service**.
2. Choose **Build and deploy from a Git repository** and connect your GitHub repository.
3. Configure:

| Render Setting | Value | Reason |
| :--- | :--- | :--- |
| **Name** | e.g., `open-dpp` | Determines default URL `https://open-dpp.onrender.com` (or with random suffix). |
| **Region** | Same region as Atlas (e.g., `Frankfurt (EU Central)`) | Minimizes MongoDB transaction latency. |
| **Branch** | `main` | Deploys on push when Auto-Deploy is enabled. |
| **Root Directory** | *(leave empty)* | Monorepo root is required by `Dockerfile`. |
| **Runtime** | **Docker** | Uses the multi-stage production [`Dockerfile`](./Dockerfile). |
| **Dockerfile Path** | `./Dockerfile` | Explicit path at repo root. |
| **Docker Build Context** | `.` | Needed so all `apps/*` and `packages/*` copy in. |
| **Instance Type** | **Standard (2 GB RAM)** *(recommended)* | Prevents build/runtime OOM with NestJS, Sharp, and LangChain. |
| **Instances** | **`1`** | Preserves single-process Socket.IO, rate limits, and MCP loopback. |
| **Health Check Path** | `/api/v2/status` | Anonymous endpoint returning status & version. |
| **Auto-Deploy** | **On Commit** | Rebuilds automatically on push to `main`. |

### 4.8 Step 6: Configure Environment Variables on Render

#### Required Variables

| Key | Value / Example |
| :--- | :--- |
| `PORT` | `3000` *(Render routing & health-check port)* |
| `OPEN_DPP_PORT` | `3000` *(must match `PORT`!)* |
| `OPEN_DPP_URL` | `https://open-dpp.onrender.com` *(exact bare origin — no trailing slash or path)* |
| `OPEN_DPP_MONGODB_URI` | `mongodb+srv://open_dpp_app:<encoded-pass>@<cluster>.mongodb.net/open-dpp?retryWrites=true&w=majority&appName=<cluster>` |
| `OPEN_DPP_S3_ENDPOINT` | `nbg1.your-objectstorage.com` *(no `https://` prefix)* |
| `OPEN_DPP_S3_PORT` | `443` |
| `OPEN_DPP_S3_SSL` | `true` |
| `OPEN_DPP_S3_ACCESS_KEY` | `<your-s3-access-key>` |
| `OPEN_DPP_S3_SECRET_KEY` | `<your-s3-secret-key>` |
| `OPEN_DPP_S3_DEFAULT_BUCKET` | `open-dpp` |
| `OPEN_DPP_S3_PROFILE_PICTURE_BUCKET` | `open-dpp-profile-pictures` |
| `OPEN_DPP_MAIL_HOST` | `smtp-relay.brevo.com` |
| `OPEN_DPP_MAIL_PORT` | `587` |
| `OPEN_DPP_MAIL_USER` | `<smtp-username>` |
| `OPEN_DPP_MAIL_PASSWORD` | `<smtp-password>` |
| `OPEN_DPP_MAIL_SENDER_ADDRESS` | `no-reply@yourdomain.com` |
| `OPEN_DPP_AUTH_SECRET` | `<output of openssl rand -hex 32>` |

#### Recommended & Optional Variables

| Key | Value / Example | Notes |
| :--- | :--- | :--- |
| `OPEN_DPP_LOG_FORMAT` | `json` | Structured logs in Render log viewer. |
| `OPEN_DPP_AUTH_ADMIN_USERNAME` | `admin@yourdomain.com` | One-time bootstrap admin email (pair with password). |
| `OPEN_DPP_AUTH_ADMIN_PASSWORD` | `<strong-password>` | One-time bootstrap admin password. |
| `OPEN_DPP_INSTANCE_SIGNUP_ENABLED` | `false` | Optional: lock public self-signup. |
| `OPEN_DPP_INSTANCE_ORGANIZATION_CREATION_ENABLED` | `false` | Optional: restrict org creation to admins only. |
| `OPEN_DPP_BUILD_API_DOC` | `false` | Set `true` to mount Swagger UI at `/api`. |
| `OPEN_DPP_MISTRAL_API_KEY` | `<your-mistral-key>` | Enables per-org AI passport assistant. |
| `OPEN_DPP_PERMALINK_BASE_URL` | `https://dpp.yourdomain.com/p` | Custom default base URL for published permalinks. |
| `OPEN_DPP_CLAMAV_URL` | `http://<private-clamav-host>:9000` | Optional Render Private Service (`ajilaag/clamav-rest`). |
| `OPEN_DPP_DEFAULT_MODEL_CREATE_CAP` | `0` | `0` = unlimited passports per org. |
| `OPEN_DPP_DEFAULT_AI_TOKEN_QUOTA` | `0` | `0` = unlimited monthly AI tokens per org. |
| `OPEN_DPP_DEFAULT_MEDIA_STORAGE_CAP` | `0` | `0` = unlimited media storage (MB) per org. |
| `OPEN_DPP_DEFAULT_ORGANIZATION_MEMBER_CAP` | `0` | `0` = unlimited members per org. |
| `OPEN_DPP_OAUTH_PROVIDER_ENABLED` | `false` | If `true`, also set `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URIS`. |

> [!IMPORTANT]
> `NODE_ENV=production` is already baked into [`Dockerfile`](./Dockerfile). Do **not** override `OPEN_DPP_BACKEND_MAIN` or `OPEN_DPP_FRONTEND_ROOT`.

### 4.9 Step 7: Two-Pass `OPEN_DPP_URL` Setup & First Deploy

1. Trigger **Create Web Service** (or **Manual Deploy → Deploy latest commit**).
2. Copy the assigned Render URL (or attach a custom domain under **Settings → Custom Domains** and wait for TLS).
3. Update `OPEN_DPP_URL` to the **exact bare origin** (e.g., `https://dpp.yourdomain.com` — no trailing slash, no `/api`).
4. Click **Save Changes** to redeploy with the updated `config.json`.
5. Tighten MongoDB Atlas **Network Access** to Render's outbound IPs and remove `0.0.0.0/0`.

### 4.10 Step 8: Post-Deploy Verification Checklist

1. Check Render logs for: `Runtime configuration generated:`, `Admin Account created` *(first boot only)*, `Auth initialized`, and `Connected to MCP server: http://localhost:3000/api/v2/sse`.
2. Probe health endpoint:
   ```bash
   curl -i https://<your-domain>/api/v2/status
   ```
3. Smoke-test in browser: admin login, org creation + email invite (SMTP), template/passport creation + image upload (MongoDB txns + Sharp + S3), publish + permalink/GS1 link, and optional AI chat WebSocket.

### 4.11 Optional: Declarative `render.yaml` Blueprint Snippet

Save as `render.yaml` at your repo root to manage the service as IaC (secrets with `sync: false` are filled in via the Render Dashboard):

```yaml
services:
  - type: web
    name: open-dpp
    runtime: docker
    branch: main
    dockerfilePath: ./Dockerfile
    dockerContext: .
    region: frankfurt
    plan: standard
    numInstances: 1
    healthCheckPath: /api/v2/status
    autoDeploy: true
    envVars:
      - key: PORT
        value: "3000"
      - key: OPEN_DPP_PORT
        value: "3000"
      - key: OPEN_DPP_URL
        sync: false
      - key: OPEN_DPP_LOG_FORMAT
        value: json
      - key: OPEN_DPP_MONGODB_URI
        sync: false
      - key: OPEN_DPP_S3_ENDPOINT
        sync: false
      - key: OPEN_DPP_S3_PORT
        value: "443"
      - key: OPEN_DPP_S3_SSL
        value: "true"
      - key: OPEN_DPP_S3_ACCESS_KEY
        sync: false
      - key: OPEN_DPP_S3_SECRET_KEY
        sync: false
      - key: OPEN_DPP_S3_DEFAULT_BUCKET
        value: open-dpp
      - key: OPEN_DPP_S3_PROFILE_PICTURE_BUCKET
        value: open-dpp-profile-pictures
      - key: OPEN_DPP_MAIL_HOST
        sync: false
      - key: OPEN_DPP_MAIL_PORT
        value: "587"
      - key: OPEN_DPP_MAIL_USER
        sync: false
      - key: OPEN_DPP_MAIL_PASSWORD
        sync: false
      - key: OPEN_DPP_MAIL_SENDER_ADDRESS
        sync: false
      - key: OPEN_DPP_AUTH_SECRET
        generateValue: true
      - key: OPEN_DPP_AUTH_ADMIN_USERNAME
        sync: false
      - key: OPEN_DPP_AUTH_ADMIN_PASSWORD
        sync: false
      - key: OPEN_DPP_MISTRAL_API_KEY
        sync: false
```

### 4.12 Troubleshooting Common Render & Atlas Issues

| Symptom | Root Cause | Fix |
| :--- | :--- | :--- |
| `Environment is not properly configured` | Missing or malformed env var (trailing slash, non-boolean string, missing S3/SMTP key) | Check Section 2 & 4.8 and fix the reported Zod field path. |
| Health check timeout / `No open ports detected` | `PORT` and `OPEN_DPP_PORT` mismatch | Set **both** `PORT=3000` and `OPEN_DPP_PORT=3000`. |
| `MongoServerSelectionError` / timeout | Atlas IP allowlist blocks Render, or unencoded password | Add Render Outbound IPs in Atlas and URL-encode password chars. |
| Writes land in `test` database on Atlas | DB name omitted from `OPEN_DPP_MONGODB_URI` | Add `/open-dpp` before `?` in `OPEN_DPP_MONGODB_URI`. |
| `Bucket does not exist` | S3 buckets not pre-created or wrong name | Create both buckets beforehand. |
| S3 signature / region error | Endpoint rejects hardcoded `region: "nbg1"` | Use Hetzner `nbg1`, Cloudflare R2, or adjust `MediaService`. |
| Emails never send / SMTP hangs | Blocked port `25`, or port `465` without `secure: true` | Switch to **port `587` (STARTTLS)**. |
| Invalid origin / CSRF error on sign-in | `OPEN_DPP_URL` mismatch | Set exact `https://<domain>` (no trailing slash) and redeploy. |
| `MCP connect failed` crash | Loopback SSE connection failed or OOM during boot | Verify `OPEN_DPP_PORT` matches listening port and plan has ≥2 GB RAM. |
| Build or runtime OOM kill | Free tier (512 MB) exhausted | Upgrade to **Standard (2 GB RAM)**. |

---

## 5. Deploying to Cloudflare with MongoDB Atlas

This step-by-step guide deploys **open-dpp** from **GitHub** onto **[Cloudflare](https://www.cloudflare.com)** using **Cloudflare Containers**, **Cloudflare R2** (native S3 storage), and **[MongoDB Atlas](https://cloud.mongodb.com/v2)**.

### 5.1 Can I Use Docker Containers on Cloudflare?

**Yes — Docker containers are not only supported, they are required** to run open-dpp on Cloudflare:

- **Classic Cloudflare Pages / standalone Workers (`workerd`) cannot run open-dpp** because they execute in V8 isolates without native C++ addons (`sharp`/libvips), full Express 5/NestJS 11 Node runtimes, MongoDB TCP replica-set drivers, persistent Socket.IO servers, or the internal MCP loopback (`http://localhost:3000/api/v2/sse`).
- **Cloudflare Containers** (built on Workers + Durable Objects) runs your actual **Docker container** behind a thin Worker proxy:
  - **Option A — Build from `./Dockerfile`:** Point `wrangler.jsonc` at `./Dockerfile`; Wrangler builds and pushes the image to Cloudflare's internal registry automatically.
  - **Option B — Pull a prebuilt image:** Point `wrangler.jsonc` directly at `"image": "ghcr.io/open-dpp/open-dpp:latest"` (public GHCR image built by `.github/workflows/build.yml`) to skip Docker rebuilds during deploys.
- **Alternative — Hybrid:** Run the Docker container on an external host (VPS / Render) and put **Cloudflare DNS, WAF, Tunnel, and Cloudflare R2** in front of it if you want static outbound IPs for Atlas or fixed always-on pricing.

### 5.2 Deployment Architecture

```mermaid
flowchart LR
    GH["GitHub Repository\n(branch: main)"] -->|Workers Builds\n(wrangler deploy)| Edge["Cloudflare Worker\n+ Durable Object\n(OpenDppContainer, max_instances: 1)"]
    Edge -->|HTTP + WebSocket\ndefaultPort: 3000| Container["Cloudflare Container\n(./Dockerfile or ghcr.io image)\nOPEN_DPP_PORT=3000"]

    Container -->|TLS mongodb+srv://\nDynamic egress IPs| Atlas[("MongoDB Atlas\ncloud.mongodb.com/v2\n(M0+ Replica Set)")]
    Container -->|HTTPS Port 443\nS3 API (SSL=true)| R2[("Cloudflare R2\n2 private buckets\n(zero egress fees)")]
    Container -->|STARTTLS Port 587\nSMTP Auth| SMTP["SMTP Provider\n(Brevo / Resend / Mailgun)"]
    Container -.->|Optional HTTPS| Mistral["Mistral AI API\n(OPEN_DPP_MISTRAL_API_KEY)"]
    Container -.->|Optional HTTP| ClamAV["ClamAV REST Service\n(OPEN_DPP_CLAMAV_URL)"]

    Users["Users / API Clients /\nGS1 Scanners"] -->|HTTPS 443 + WSS| Edge
```

### 5.3 Prerequisites, Instance Types & Pricing

- **Cloudflare Workers Paid plan** (**\$5/month base**) is required for Cloudflare Containers.
  - Included allotment: **25 GiB-hours** of memory and **375 vCPU-minutes** per month.
  - Metered rates beyond allowance: memory/disk billed per provisioned GiB-second while awake (`\$0.0000025 / GiB-s`); CPU billed on active usage (`\$0.000020 / vCPU-s`); egress (`\$0.025/GB` NA/EU after 1 TB free).
- **Instance Types**:

| Instance Type | vCPU | RAM | Disk | Suitability for open-dpp |
| :--- | :--- | :--- | :--- | :--- |
| `lite` | 1/16 | 256 MiB | 2 GB | Too small (will OOM) |
| `basic` | 1/4 | 1 GiB | 4 GB | Tight; testing only |
| **`standard-1`** | 1/2 | **4 GiB** | 8 GB | **Recommended default** |
| **`standard-2`** | 1 | **6 GiB** | 12 GB | Best for busy production / bulk imports |
| `standard-3` | 2 | 8 GiB | 16 GB | High throughput |
| `standard-4` | 4 | 12 GiB | 20 GB | Heavy workloads |

> [!WARNING]
> **Scale-to-zero (`sleepAfter`) trade-off**: When a container goes idle past `sleepAfter`, Cloudflare stops it — terminating active **Socket.IO AI chat WebSockets** and cutting **MongoDB Atlas TCP pools** (which reconnect on the next cold start). Set a longer window (e.g., `"12h"` or `"24h"`) for smoother UX, noting you are billed for active awake duration.

### 5.4 Step 1: Set Up MongoDB Atlas

Follow the same cluster & user creation steps from [Section 4.3](#43-step-1-set-up-mongodb-atlas), with one critical Cloudflare difference:

> [!CAUTION]
> **Dynamic outbound IPs**: Cloudflare Containers egress across Cloudflare's global edge network rather than a single static IP. Under **Atlas → Security → Network Access**, allow **`0.0.0.0/0`** protected by a **very strong, dedicated SCRAM password** (or route traffic through a dedicated egress proxy if your compliance policy forbids `0.0.0.0/0`).

Use a full SRV URI containing the database name (`/open-dpp`):

```text
mongodb+srv://open_dpp_app:<URL_ENCODED_PASSWORD>@<cluster>.mongodb.net/open-dpp?retryWrites=true&w=majority&appName=<cluster>
```

### 5.5 Step 2: Set Up Cloudflare R2 (Native S3 Storage)

Cloudflare R2 pairs natively with open-dpp with zero egress fees:

1. In the **Cloudflare Dashboard**, open **R2 Object Storage**.
2. Create **two private buckets** (no public access needed; the backend proxies downloads):
   - `open-dpp`
   - `open-dpp-profile-pictures`
3. Under **R2 → Manage R2 API Tokens**, create an API token with **Object Read & Write** permission scoped to those two buckets.
4. Record:
   - `OPEN_DPP_S3_ENDPOINT`: `<ACCOUNT_ID>.r2.cloudflarestorage.com` *(no `https://` prefix)*
   - `OPEN_DPP_S3_PORT`: `443`
   - `OPEN_DPP_S3_SSL`: `true`
   - `OPEN_DPP_S3_ACCESS_KEY`: `<R2 Access Key ID>`
   - `OPEN_DPP_S3_SECRET_KEY`: `<R2 Secret Access Key>`

### 5.6 Step 3: Set Up SMTP Email Delivery

Cloudflare Workers/Containers do not replace Nodemailer SMTP for `EmailService`. Provision an external SMTP provider on **port `587` (STARTTLS)** as shown in [Section 4.5](#45-step-3-set-up-smtp-email-delivery).

### 5.7 Step 4: Add the Cloudflare Containers Wrapper (`wrangler.jsonc` & Worker)

Add a thin Worker wrapper (either in a separate deployment repo/directory pointing at the prebuilt image, or alongside the repo) using `wrangler` and `@cloudflare/containers`:

```bash
npm install wrangler @cloudflare/containers
```

#### `wrangler.jsonc`

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "open-dpp",
  "main": "src/index.ts",
  "compatibility_date": "2026-12-01",
  "containers": [
    {
      "class_name": "OpenDppContainer",
      // Option A: build from this repo's Dockerfile
      "image": "./Dockerfile",
      // Option B: pull the prebuilt GHCR image instead (skips local/CI rebuild):
      // "image": "ghcr.io/open-dpp/open-dpp:latest",
      "instance_type": "standard-1",
      "max_instances": 1
    }
  ],
  "durable_objects": {
    "bindings": [
      {
        "name": "OPEN_DPP_CONTAINER",
        "class_name": "OpenDppContainer"
      }
    ]
  },
  "migrations": [
    {
      "tag": "v1",
      "new_sqlite_classes": ["OpenDppContainer"]
    }
  ],
  "vars": {
    "OPEN_DPP_PORT": "3000",
    "OPEN_DPP_URL": "https://open-dpp.<your-subdomain>.workers.dev",
    "OPEN_DPP_LOG_FORMAT": "json",
    "OPEN_DPP_S3_PORT": "443",
    "OPEN_DPP_S3_SSL": "true",
    "OPEN_DPP_S3_DEFAULT_BUCKET": "open-dpp",
    "OPEN_DPP_S3_PROFILE_PICTURE_BUCKET": "open-dpp-profile-pictures",
    "OPEN_DPP_MAIL_PORT": "587"
  }
}
```

#### `src/index.ts`

```typescript
import { Container } from "@cloudflare/containers";

export interface Env {
  OPEN_DPP_CONTAINER: DurableObjectNamespace<OpenDppContainer>;
  // Non-secret vars (from wrangler.jsonc `vars`)
  OPEN_DPP_PORT: string;
  OPEN_DPP_URL: string;
  OPEN_DPP_LOG_FORMAT: string;
  OPEN_DPP_S3_PORT: string;
  OPEN_DPP_S3_SSL: string;
  OPEN_DPP_S3_DEFAULT_BUCKET: string;
  OPEN_DPP_S3_PROFILE_PICTURE_BUCKET: string;
  OPEN_DPP_MAIL_PORT: string;
  // Encrypted secrets (via `wrangler secret put`)
  OPEN_DPP_MONGODB_URI: string;
  OPEN_DPP_S3_ENDPOINT: string;
  OPEN_DPP_S3_ACCESS_KEY: string;
  OPEN_DPP_S3_SECRET_KEY: string;
  OPEN_DPP_MAIL_HOST: string;
  OPEN_DPP_MAIL_USER: string;
  OPEN_DPP_MAIL_PASSWORD: string;
  OPEN_DPP_MAIL_SENDER_ADDRESS: string;
  OPEN_DPP_AUTH_SECRET: string;
  OPEN_DPP_AUTH_ADMIN_USERNAME?: string;
  OPEN_DPP_AUTH_ADMIN_PASSWORD?: string;
  OPEN_DPP_MISTRAL_API_KEY?: string;
}

export class OpenDppContainer extends Container<Env> {
  defaultPort = 3000;
  // Higher value reduces WebSocket disconnects & MongoDB cold-start reconnects
  sleepAfter = "12h";

  constructor(ctx: DurableObjectState, env: Env) {
    super(ctx, env);
    this.ctx.blockConcurrencyWhile(async () => {
      this.envVars = {
        NODE_ENV: "production",
        OPEN_DPP_PORT: env.OPEN_DPP_PORT,
        OPEN_DPP_URL: env.OPEN_DPP_URL,
        OPEN_DPP_LOG_FORMAT: env.OPEN_DPP_LOG_FORMAT,
        OPEN_DPP_MONGODB_URI: env.OPEN_DPP_MONGODB_URI,
        OPEN_DPP_S3_ENDPOINT: env.OPEN_DPP_S3_ENDPOINT,
        OPEN_DPP_S3_PORT: env.OPEN_DPP_S3_PORT,
        OPEN_DPP_S3_SSL: env.OPEN_DPP_S3_SSL,
        OPEN_DPP_S3_ACCESS_KEY: env.OPEN_DPP_S3_ACCESS_KEY,
        OPEN_DPP_S3_SECRET_KEY: env.OPEN_DPP_S3_SECRET_KEY,
        OPEN_DPP_S3_DEFAULT_BUCKET: env.OPEN_DPP_S3_DEFAULT_BUCKET,
        OPEN_DPP_S3_PROFILE_PICTURE_BUCKET: env.OPEN_DPP_S3_PROFILE_PICTURE_BUCKET,
        OPEN_DPP_MAIL_HOST: env.OPEN_DPP_MAIL_HOST,
        OPEN_DPP_MAIL_PORT: env.OPEN_DPP_MAIL_PORT,
        OPEN_DPP_MAIL_USER: env.OPEN_DPP_MAIL_USER,
        OPEN_DPP_MAIL_PASSWORD: env.OPEN_DPP_MAIL_PASSWORD,
        OPEN_DPP_MAIL_SENDER_ADDRESS: env.OPEN_DPP_MAIL_SENDER_ADDRESS,
        OPEN_DPP_AUTH_SECRET: env.OPEN_DPP_AUTH_SECRET,
        ...(env.OPEN_DPP_AUTH_ADMIN_USERNAME && {
          OPEN_DPP_AUTH_ADMIN_USERNAME: env.OPEN_DPP_AUTH_ADMIN_USERNAME,
        }),
        ...(env.OPEN_DPP_AUTH_ADMIN_PASSWORD && {
          OPEN_DPP_AUTH_ADMIN_PASSWORD: env.OPEN_DPP_AUTH_ADMIN_PASSWORD,
        }),
        ...(env.OPEN_DPP_MISTRAL_API_KEY && {
          OPEN_DPP_MISTRAL_API_KEY: env.OPEN_DPP_MISTRAL_API_KEY,
        }),
      };
    });
  }

  override onStart() {
    console.log("open-dpp container started");
  }

  override onStop() {
    console.log("open-dpp container stopped (sleepAfter reached or evicted)");
  }
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // Route all traffic to one named Durable Object so Socket.IO, Better Auth
    // rate limits, and the internal MCP server stay single-instance.
    const id = env.OPEN_DPP_CONTAINER.idFromName("open-dpp-primary");
    const stub = env.OPEN_DPP_CONTAINER.get(id);
    return stub.fetch(request);
  },
};
```

> **Tip:** `this.ctx.blockConcurrencyWhile(...)` ensures all Worker secrets are populated into `this.envVars` before the container launches.

### 5.8 Step 5: Configure Non-Secret Vars & Encrypted Secrets

Never put passwords, API keys, or connection strings inside `wrangler.jsonc`. Upload them as encrypted Worker secrets:

```bash
npx wrangler secret put OPEN_DPP_MONGODB_URI
npx wrangler secret put OPEN_DPP_S3_ENDPOINT
npx wrangler secret put OPEN_DPP_S3_ACCESS_KEY
npx wrangler secret put OPEN_DPP_S3_SECRET_KEY
npx wrangler secret put OPEN_DPP_MAIL_HOST
npx wrangler secret put OPEN_DPP_MAIL_USER
npx wrangler secret put OPEN_DPP_MAIL_PASSWORD
npx wrangler secret put OPEN_DPP_MAIL_SENDER_ADDRESS
npx wrangler secret put OPEN_DPP_AUTH_SECRET        # openssl rand -hex 32
npx wrangler secret put OPEN_DPP_AUTH_ADMIN_USERNAME
npx wrangler secret put OPEN_DPP_AUTH_ADMIN_PASSWORD
# Optional:
npx wrangler secret put OPEN_DPP_MISTRAL_API_KEY
```

*(For local testing with `npx wrangler dev`, put the same values in a gitignored `.dev.vars` file.)*

### 5.9 Step 6: Connect GitHub via Cloudflare Workers Builds (or GitHub Actions)

#### Option 1 — Cloudflare Dashboard (Workers Builds)

1. Go to **Cloudflare Dashboard → Workers & Pages**.
2. Create your Worker (matching `"name": "open-dpp"` in `wrangler.jsonc`).
3. Open **Settings → Builds → Connect** and link your **GitHub** repository.
4. Set:
   - **Production branch:** `main`
   - **Deploy command:** `npx wrangler deploy`
5. Push to `main` — Cloudflare Workers Builds builds/pushes the container image and rolls out the Worker automatically.

#### Option 2 — GitHub Actions

Alternatively, deploy from `.github/workflows/deploy-cloudflare.yml` using `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` repository secrets:

```yaml
name: Deploy to Cloudflare Containers
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
      - run: npm install
      - uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

### 5.10 Step 7: Two-Pass `OPEN_DPP_URL` Setup & Custom Domain

1. Run the first deploy (via push to `main` or `npx wrangler deploy`).
2. Copy the assigned `https://open-dpp.<your-subdomain>.workers.dev` URL, **or** attach a domain under **Workers & Pages → open-dpp → Settings → Domains & Routes**.
3. Update `OPEN_DPP_URL` in `wrangler.jsonc` `vars` to the **exact bare origin** (no trailing slash, no `/api`).
4. Redeploy so `docker/startup.sh` regenerates `config.json` and Better Auth uses the matching origin.

### 5.11 Step 8: Post-Deploy Verification Checklist

1. Stream Worker & container logs:
   ```bash
   npx wrangler tail
   ```
   Confirm `Runtime configuration generated:`, `Auth initialized`, and `Connected to MCP server: http://localhost:3000/api/v2/sse`.
2. Probe health endpoint:
   ```bash
   curl -i https://<your-domain>/api/v2/status
   ```
3. Verify in browser: admin sign-in, org invite (SMTP), image upload/download (R2), published permalink / GS1 link, and optional AI chat WebSocket (`/api/v2/ai-socket`).

### 5.12 Platform Comparison: Render vs. Cloudflare Containers vs. Hybrid

| Factor | Render Web Service | Cloudflare Containers | Hybrid (Cloudflare Edge + VPS/Render) |
| :--- | :--- | :--- | :--- |
| **Runs open-dpp Docker directly?** | Yes | Yes (`./Dockerfile` or `ghcr.io` image) | Yes (on external host) |
| **Billing model** | Flat monthly tier | \$5/mo base + scale-to-zero metered | VPS/Render fee + free/cheap CF edge |
| **Cold starts / idle sleep** | None on paid Starter/Standard | Yes, after `sleepAfter` | None |
| **Socket.IO persistence** | Always-on (single instance) | Active until `sleepAfter` | Always-on |
| **MongoDB Atlas IP allowlist** | Static outbound IPs (paid plans) | Dynamic edge IPs (`0.0.0.0/0` + strong auth) | Static IP from VPS/Render |
| **S3 storage pairing** | External (R2 / Hetzner / AWS) | Native **Cloudflare R2** (zero egress) | Native **Cloudflare R2** |
| **Extra wrapper code needed?** | None (uses repo `Dockerfile` as-is) | Yes (`wrangler.jsonc` + `src/index.ts`) | Optional `cloudflared` tunnel |

### 5.13 Troubleshooting Common Cloudflare & Atlas Issues

| Symptom | Root Cause | Fix |
| :--- | :--- | :--- |
| `Environment is not properly configured` | Secret missing from `this.envVars` or not uploaded via `wrangler secret put` | Confirm variable exists in `wrangler secret list` **and** is forwarded inside `OpenDppContainer` constructor. |
| Container unreachable / 502 | Port mismatch between `defaultPort` and `OPEN_DPP_PORT` | Keep both `defaultPort = 3000` and `OPEN_DPP_PORT = "3000"`. |
| Socket.IO chat disconnects after idle | `sleepAfter` spun the container down | Increase `sleepAfter` (e.g., `"24h"`) or expect client reconnects. |
| `MongoServerSelectionError` | Atlas IP allowlist blocks Cloudflare egress or password not URL-encoded | Allow `0.0.0.0/0` with strong SCRAM password and URL-encode special characters in `OPEN_DPP_MONGODB_URI`. |
| R2 `Bucket does not exist` / auth fail | Buckets not created or R2 endpoint includes `https://` | Pre-create `open-dpp` and `open-dpp-profile-pictures`; set endpoint to `<ACCOUNT_ID>.r2.cloudflarestorage.com`. |
| SMTP hang / error | Port `25` or `465` used | Use **port `587` (STARTTLS)**. |
| Sign-in invalid origin error | `OPEN_DPP_URL` does not match browser domain | Set exact `https://<domain>` in `wrangler.jsonc` `vars` and redeploy. |
| `MCP connect failed` crash | Loopback SSE failed or instance too small | Use `standard-1` (4 GiB) or larger and ensure `OPEN_DPP_PORT` matches `defaultPort`. |
| Docker `--build-arg` ignored | Wrangler container builds may not forward arbitrary build args | Rely on `docker/startup.sh` runtime config (already the repo default); no build args are required. |

---

## 6. Additional Resources

- **Architecture & Technical Reference**: [`README-DETAIL.md`](./README-DETAIL.md)
- **Project Overview**: [`README.md`](./README.md)
- **Official Docs**: <https://docs.open-dpp.de> (source in [`docs/`](./docs))
- **Production Setup Docs**: [`docs/guides/production-setup.md`](./docs/guides/production-setup.md)
- **Contributing Guide**: [`CONTRIBUTING.md`](./CONTRIBUTING.md)
- **Releasing Guide**: [`RELEASING.md`](./RELEASING.md)
