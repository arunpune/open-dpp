# <div align="center"><img src="https://github.com/user-attachments/assets/4ecd546b-ad7c-4c1d-bee4-e06518c41ec8" width="100"/> </br>open-dpp — Detailed Architecture & Technical Documentation</div>

> **Version:** `6.1.1` &nbsp;|&nbsp; **License:** `LGPL-3.0-only` &nbsp;|&nbsp; **Package Manager:** `pnpm@11.26.0` + Turborepo &nbsp;|&nbsp; **Repository:** open-dpp GmbH

**open-dpp** is an open-source platform for creating, managing, publishing, resolving, and sharing **Digital Product Passports (DPPs)**. It is built around the **IEC 63278 Asset Administration Shell (AAS)** standard and **GS1 Digital Link** identifiers to support emerging EU regulatory frameworks such as the **Ecodesign for Sustainable Products Regulation (ESPR)** and the **EU Batteries Regulation**.

> **Maturity Note** (per `docs/home/about.md`): open-dpp is under active development and evolving rapidly. Features, APIs, and internal architecture may change frequently; evaluate carefully before running in production.

---

## Table of Contents

1. [Relationship to README.md](#1-relationship-to-readmemd)
2. [High-Level System Architecture](#2-high-level-system-architecture)
3. [Monorepo Structure & Workspace Packages](#3-monorepo-structure--workspace-packages)
4. [Technology Stack](#4-technology-stack)
5. [Core Domain Architecture & Design Patterns](#5-core-domain-architecture--design-patterns)
6. [Backend Module Catalog (`apps/main`)](#6-backend-module-catalog-appsmain)
7. [Key Technical Deep Dives & Data Flows](#7-key-technical-deep-dives--data-flows)
   - 7.1 [Authentication, Authorization, OAuth Provider & Multi-Tenancy](#71-authentication-authorization-oauth-provider--multi-tenancy)
   - 7.2 [API Versioning, Routing, Body Limits & OpenAPI](#72-api-versioning-routing-body-limits--openapi)
   - 7.3 [GS1 Digital Link Resolution & Permalinks](#73-gs1-digital-link-resolution--permalinks)
   - 7.4 [AI Assistant & MCP (Model Context Protocol) Architecture](#74-ai-assistant--mcp-model-context-protocol-architecture)
   - 7.5 [Bulk Import Pipeline](#75-bulk-import-pipeline)
   - 7.6 [Traceability Events](#76-traceability-events)
   - 7.7 [Media Storage & Upload Security Pipeline](#77-media-storage--upload-security-pipeline)
   - 7.8 [Policies, Quotas & Resource Limits](#78-policies-quotas--resource-limits)
   - 7.9 [Presentation Configurations & Branding](#79-presentation-configurations--branding)
   - 7.10 [Observability, Middleware & Transactional Email](#710-observability-middleware--transactional-email)
8. [Frontend Architecture (`apps/client`)](#8-frontend-architecture-appsclient)
9. [Shared Workspace Packages (`packages/*`)](#9-shared-workspace-packages-packages)
10. [Domain Glossary](#10-domain-glossary)
11. [Environment & Configuration Reference](#11-environment--configuration-reference)
12. [Deployment, Docker & Local Development](#12-deployment-docker--local-development)
13. [Deploying to Render with MongoDB Atlas](#13-deploying-to-render-with-mongodb-atlas)
    - 13.1 [Deployment Architecture](#131-deployment-architecture)
    - 13.2 [Prerequisites & External Service Requirements](#132-prerequisites--external-service-requirements)
    - 13.3 [Step 1: Set Up MongoDB Atlas](#133-step-1-set-up-mongodb-atlas)
    - 13.4 [Step 2: Set Up S3-Compatible Object Storage](#134-step-2-set-up-s3-compatible-object-storage)
    - 13.5 [Step 3: Set Up SMTP Email Delivery](#135-step-3-set-up-smtp-email-delivery)
    - 13.6 [Step 4: Generate Secrets](#136-step-4-generate-secrets)
    - 13.7 [Step 5: Create the Render Web Service from GitHub](#137-step-5-create-the-render-web-service-from-github)
    - 13.8 [Step 6: Configure Environment Variables on Render](#138-step-6-configure-environment-variables-on-render)
    - 13.9 [Step 7: Two-Pass `OPEN_DPP_URL` Setup & First Deploy](#139-step-7-two-pass-open_dpp_url-setup--first-deploy)
    - 13.10 [Step 8: Post-Deploy Verification Checklist](#1310-step-8-post-deploy-verification-checklist)
    - 13.11 [Optional: Declarative `render.yaml` Blueprint Snippet](#1311-optional-declarative-renderyaml-blueprint-snippet)
    - 13.12 [Troubleshooting Common Render & Atlas Issues](#1312-troubleshooting-common-render--atlas-issues)
14. [Testing Strategy, Code Quality & CI/CD](#14-testing-strategy-code-quality--cicd)
15. [Documentation Drift & Notable Implementation Details](#15-documentation-drift--notable-implementation-details)
16. [Additional Resources & Contributing](#16-additional-resources--contributing)

---

## 1. Relationship to README.md

The root [`README.md`](./README.md) intentionally serves as a minimal landing page covering:

- Project overview (open-source platform for managing digital product passports).
- Quick-start local installation (`curl -fsSL https://install.open-dpp.de | bash`, or `./scripts/setup.sh` inside a cloned repository, serving the app at `http://localhost:3000`).
- Pointers to the public documentation site (`https://docs.open-dpp.de` and `docs/`) and [`CONTRIBUTING.md`](./CONTRIBUTING.md).

This document (**`README-DETAIL.md`**) provides the full engineering blueprint derived directly from the repository source code, configuration files, infrastructure definitions, and CI workflows.

---

## 2. High-Level System Architecture

In production, open-dpp ships as a **single unified Node.js container** that serves both the NestJS REST/WebSocket/MCP backend and the compiled Vue 3 SPA static bundle (`apps/client/dist`). In local development, the NestJS backend on port `3000` reverse-proxies all non-`/api` and non-GS1-resolver traffic (including WebSocket HMR upgrades) to the Vite dev server on port `5173`.

```mermaid
flowchart TB
    subgraph Clients["Clients & External Callers"]
        Browser["Web Browser (Vue 3 SPA)"]
        ExtAPI["External Systems (API Key / Integrations)"]
        OAuthClient["Trusted OAuth Client (Optional)"]
        Scanner["QR / Barcode Scanner (GS1 Digital Link)"]
    end

    subgraph Runtime["open-dpp Application Container (Port 3000)"]
        direction TB
        Proxy["Express Middleware\n(Correlation ID, Logger, Body Limits,\nv1 Redirect / Dev Vite Proxy)"]
        SPA["Static SPA Bundle\n(apps/client/dist + runtime config.json)"]
        Guards["Global Guards\n(AuthGuard + PolicyGuard)"]
        GS1["GS1 Resolver Controller\n(/gs1/v1/01/:gtin/...)"]
        REST["NestJS REST Controllers\n(/api/v1 & /api/v2)"]
        Auth["Better Auth + Plugins\n(Session, API Key, Org, Admin, OAuth/JWT)"]
        WS["Socket.IO ChatGateway\n(/api/v2/ai-socket)"]
        Agent["ChatService + LangGraph ReAct Agent\n(ChatMistralAI + McpClientService)"]
        MCP["Internal MCP Server\n(@rekog/mcp-nest: /api/v2/sse, /messages)"]
        Domain["DDD Domain Layer\n(AAS / Passports / Templates / Bulk Import /\nPermalinks / Analytics / Activity History)"]
    end

    subgraph Infra["Backing Services"]
        Mongo[("MongoDB 7.0\n(Replica Set rs0)\nTransactions + Data + Auth")]
        S3[("RustFS (S3-Compatible)\nVersioned Buckets:\ndpp & profile-pictures")]
        Mail["Mailpit (Dev) / SMTP Server\n(MJML Transactional Emails)"]
        ClamAV["ClamAV REST (Optional)\nVirus Scanning (/scan)"]
        Mistral["Mistral AI API (Optional)\nLLM Inference"]
    end

    Browser --> Proxy
    ExtAPI --> Proxy
    OAuthClient --> Proxy
    Scanner --> Proxy

    Proxy -->|Static / non-API routes| SPA
    Proxy -->|/gs1/v1/...| GS1
    Proxy -->|/api/*| Guards
    Browser -.->|WebSocket| WS

    Guards --> REST
    Guards --> Auth
    GS1 --> Domain
    REST --> Domain
    Auth --> Mongo

    WS --> Agent
    Agent -->|HTTP/SSE loopback\n+ role headers| MCP
    MCP --> Domain
    Agent --> Mistral

    Domain --> Mongo
    Domain --> S3
    Domain --> Mail
    Domain --> ClamAV
```

### Key Architectural Characteristics

- **Single deployable unit, modular monolith**: All backend domains live inside `apps/main` as cohesive NestJS feature modules backed by shared workspace packages.
- **Database transactions by default**: MongoDB **must** run as a replica set (`rs0`) because AAS environment hydration, passport/template updates, and persistence rely on Mongoose multi-document transactions.
- **Runtime configuration injection**: A single immutable Docker image can serve any domain; `docker/startup.sh` writes `config.json` with `{ "API_URL": "${OPEN_DPP_URL}/api" }` at container boot before launching Node.
- **No anonymous S3 reads**: Object storage buckets (`dpp`, `profile-pictures`) have versioning enabled and no public-read policy; the backend streams downloads through authenticated or permalink-checked endpoints.
- **Loopback MCP security boundary**: Even the built-in AI assistant reads product passport data exclusively via the MCP server tool (`product-passport-tool`), passing `x-user-role` and `x-member-role` headers so AAS field-level access control is enforced identically for AI and human callers.

---

## 3. Monorepo Structure & Workspace Packages

open-dpp uses **pnpm workspaces** (`pnpm-workspace.yaml`) orchestrated by **Turborepo** (`turbo.json`).

### Workspace Policy

- `injectWorkspacePackages: true` ensures strict workspace dependency resolution.
- **Supply-chain security gate**: `minimumReleaseAge: 1440` (24 hours) prevents installing newly published npm versions until they have aged at least one day, with explicit `minimumReleaseAgeExclude` entries reserved for vetted Renovate security updates.

```text
open-dpp/
├── apps/
│   ├── main/                    # NestJS 11 backend API, WebSocket gateway, MCP server & SPA host (port 3000)
│   ├── client/                  # Vue 3 + Vite 7 + PrimeVue 4 + Tailwind CSS v4 frontend SPA (port 5173 dev)
│   └── e2e/                     # Playwright end-to-end test suite (multi-browser + mailpit integration)
├── packages/
│   ├── dto/                     # Public (@open-dpp/dto): Shared Zod schemas, TS types, GS1 AI helpers
│   ├── api-client/              # Public (@open-dpp/api-client): Typed Axios SDK for all APIs
│   ├── env/                     # Private (@open-dpp/env): Zod env schema, Trusted Client parser, NestJS EnvModule
│   ├── exception/               # Private (@open-dpp/exception): Domain errors, NestJS/Socket.IO filters, Zod pipe
│   ├── permission/              # Private (@open-dpp/permission): CASL organization ability helpers
│   └── testing/                 # Private (@open-dpp/testing): Fishery factories for test fixtures
├── docs/                        # VitePress documentation site (@open-dpp/docs, deployed to GitHub Pages)
├── docker/
│   └── startup.sh               # Container entrypoint: generates runtime config.json and starts backend
├── scripts/
│   ├── setup.sh                 # Idempotent one-command Docker Compose setup script
│   └── gs1-generator/           # TypeScript generator (`pnpm run gen:gs1`) for GS1 AI metadata tables
├── .changeset/                  # Changesets versioning & changelog configuration
├── .github/
│   ├── workflows/               # build.yml, e2e.yml, release.yml, docs.yml
│   ├── ISSUE_TEMPLATE/          # Bug report and user story templates
│   └── FUNDING.yml
├── Dockerfile                   # Multi-stage production build (node:25-slim)
├── docker-compose.yml           # Example full-stack deployment (open-dpp, mongo, rustfs, rustfs-init, mailpit)
├── docker-compose.dev.yml       # Local dev backing services (mongo w/ keyfile, rustfs, rustfs-init, mailpit)
├── Makefile                     # Convenience targets (dev, test, full, clean-*)
├── turbo.json                   # Turborepo task graph (build, docs:build, check-ts, dev, test, e2e-test)
├── .oxlintrc.json               # Oxlint configuration
├── .oxfmtrc.json                # Oxfmt formatting configuration (Tailwind class sorting, import sorting)
├── renovate.json5               # Automated dependency updates
├── CONTEXT.md                   # Ubiquitous domain language glossary (identity & orgs)
├── CLAUDE.md                    # Developer/agent conventions summary
├── CONTRIBUTING.md              # Contribution guidelines & changeset requirements
└── RELEASING.md                 # Release process documentation
```

### Turborepo Task Graph (`turbo.json`)

| Task | Depends On | Cached / Outputs | Purpose |
| :--- | :--- | :--- | :--- |
| `build` | `^build` | `dist/**` | Topological build of packages then apps |
| `docs:build` | `^docs:build` | `.vitepress/dist/**` | Builds VitePress documentation site |
| `check-ts` | `^check-ts` | Yes | TypeScript type checking across workspaces |
| `dev` | — | Persistent, uncached | Concurrent dev servers |
| `test` | — | Uncached (`.env` input) | Unit & integration tests |
| `e2e-test` | — | Uncached (`.env` input) | Playwright E2E suite |
| `test:debug` | — | Persistent, uncached | Debug runner |

---

## 4. Technology Stack

All versions below are verified directly from the workspace `package.json`, `Dockerfile`, and Compose files.

### Core Runtime & Build Tooling

| Category | Technology | Version / Details |
| :--- | :--- | :--- |
| Runtime | Node.js | `25-slim` in Docker (`Dockerfile`); `24` in GitHub Actions CI |
| Language | TypeScript | `^5.9.3` (frontend uses `vue-tsc ^3.3.11`) |
| Monorepo | pnpm / Turborepo | `pnpm@11.26.0`, `turbo ^2.9.18` |
| Env Injection | `@dotenvx/dotenvx` | `^1.75.1` (loads `.env.dev` and `.env` in dev/test scripts) |
| Linter / Formatter | Oxlint / Oxfmt | `oxlint ^1.69.0`, `oxfmt ^0.45.0` (with import & Tailwind class sorting) |
| Versioning / Release | Changesets | `@changesets/cli ^2.31.1`, `@changesets/changelog-github ^0.6.0` |

### Backend (`apps/main`)

| Category | Technology | Version | Role |
| :--- | :--- | :--- | :--- |
| Framework | NestJS | `^11.2.5` (`core`, `common`, `platform-express`, `config`, `axios`, `serve-static`, `websockets`, `platform-socket.io`, `throttler`, `microservices`) | Modular DI backend, HTTP, WebSockets |
| HTTP Server | Express | `^5.2.1` | Underlying HTTP adapter, custom body-size middleware |
| Reverse Proxy (Dev) | `http-proxy-3` | `^1.23.3` | Proxies SPA & HMR requests to Vite in non-production |
| Database / ODM | MongoDB / Mongoose | `mongo:7.0`, `mongodb ~7.2`, `mongoose ^9.7.0`, `@nestjs/mongoose ^11.0.4` | Document store with replica-set transactions |
| Authentication | Better Auth | `better-auth ^1.6.17`, `@better-auth/api-key`, `@better-auth/oauth-provider`, `@better-auth/core` | Sessions, API keys, Organizations, Admin, optional OAuth/OIDC Provider |
| Authorization | Custom `AasAbility` + CASL | `@casl/ability` (in `@open-dpp/permission`) | Hierarchical AAS ABAC + Organization RBAC |
| Validation & OpenAPI | Zod + `zod-openapi` | `zod ^4.4.3`, `zod-openapi ^5.4.6`, `@nestjs/swagger ^11.4.7` | Schema validation & OpenAPI 3.1.0 doc generation |
| AI & Agent Framework | LangChain / LangGraph / Mistral | `langchain ^1.4.4`, `@langchain/core ^1.1.48`, `@langchain/langgraph ^0.4.10`, `@langchain/mistralai ^0.2.3`, `@langchain/mcp-adapters ^1.1.3` | ReAct AI assistant with tool calling & token usage tracking |
| MCP Server | `@rekog/mcp-nest` + `@modelcontextprotocol/sdk` | `^1.9.11` / `^1.29.0` | Exposes passport lookup tool over SSE/messages |
| Realtime | Socket.IO | `^4.8.3` | Bidirectional AI chat transport |
| Object Storage | S3 client (`minio` SDK) + RustFS | `minio ^8.0.7` talking to `rustfs/rustfs:1.0.0-rc.6` | Versioned S3-compatible media storage |
| File Processing | `sharp`, `file-type`, `multer`, `archiver`, `xlsx` | `sharp ^0.35.4`, `file-type ^21.3.4`, `multer ^2.3.0`, `archiver ^7.0.1`, `xlsx ^0.18.5` | WebP optimization, magic-byte sniffing, uploads, archives, Excel parsing |
| Data Transformation | JSONata | `jsonata ^2.2.2` | Declarative field mapping in bulk import |
| Email | Nodemailer + MJML + Handlebars | `nodemailer ^9.1.1`, `mjml ^4.18.0`, `handlebars ^4.7.9` | Responsive localized HTML emails (`en`, `de`) |
| Utilities | `ts-pattern`, `lodash`, `dayjs`, `semver`, `uuid`, `uri-js` | Latest pinned | Pattern matching, date/version/URI handling |

### Frontend (`apps/client`)

| Category | Technology | Version | Role |
| :--- | :--- | :--- | :--- |
| Framework | Vue 3 | `^3.5.43` | Reactive SPA framework (Composition API) |
| Build Tool | Vite | `^7.3.6` (`@vitejs/plugin-vue`, `unplugin-vue-components`) | Fast dev server, ES2022 build, PrimeVue auto-imports |
| State Management | Pinia | `^3.0.4` | Modular client stores |
| Routing | Vue Router | `^5.1.0` | Nested organization routes, auth guards, smart scroll |
| UI Component Library | PrimeVue + PrimeIcons | `primevue ^4.5.5`, `@primeuix/themes ^2.0.3` (Aura preset), `@heroicons/vue ^2.2.0` | Component library with custom `OpenDppPreset` green palette |
| Styling | Tailwind CSS | `^4.3.3` (`@tailwindcss/forms`, `@tailwindcss/aspect-ratio`, PostCSS) | Utility-first styling |
| Forms & Validation | Vee-Validate + Zod | `vee-validate ^4.15.1`, `@vee-validate/zod ^4.15.1`, `zod ^4.4.3` | Schema-driven form validation |
| Internationalization | `vue-i18n` + `zod-vue-i18n` | `vue-i18n ^11.4.10`, `zod-vue-i18n ^0.0.9` | English (`en`) & German (`de`) UI + localized Zod errors |
| HTTP & Auth Clients | Axios + `@open-dpp/api-client` + `better-auth/vue` | `axios ^1.20.0`, `better-auth ^1.6.17` | Typed REST + session/org/API-key/OAuth client |
| Data Viz / Content | Chart.js, `vue-chartjs`, `qrcode`, `marked`, `dompurify`, `motion` | `chart.js ^4.5.1`, `qrcode ^1.5.4`, `marked ^17.0.6`, `dompurify ^3.4.15`, `motion ^12.40.0` | Analytics charts, QR codes, sanitized Markdown, animations |
| Realtime | `socket.io-client` | `^4.8.3` | AI chat assistant connection |

### Testing & Docs

| Layer | Tools |
| :--- | :--- |
| Backend Unit & Integration | Jest `^30.4.2`, `@swc/jest ^0.2.39`, `supertest ^7.2.2`, `mongodb-memory-server ^11.2.0` (`MongoMemoryReplSet`) |
| Frontend Unit & Component | Vitest `^4.1.11`, `jsdom ^27.4.0`, `@vue/test-utils ^2.4.11`, `@testing-library/vue ^8.1.0`, `@testing-library/jest-dom ^6.9.1` |
| End-to-End | Playwright `^1.63.0` (`apps/e2e`, Chromium/Firefox/WebKit + self-contained `account` project) |
| Test Factories | `fishery ^2.4.0` (in `@open-dpp/testing`) |
| Docs Site | VitePress `2.0.0-alpha.20` (`docs/`) |

---

## 5. Core Domain Architecture & Design Patterns

### 5.1 Four-Layer DDD Module Layout

Feature modules under `apps/main/src/<feature>/` consistently follow a Domain-Driven Design layered structure:

```text
<feature>/
├── domain/            # Pure TypeScript domain entities, value objects, invariants, visitors, policies (no NestJS/Mongoose deps)
├── application/       # Use-case orchestration & application services (e.g. transaction boundaries, cross-module coordination)
├── infrastructure/    # Mongoose @Schema definitions, repository adapters, external SDK integrations (S3, LLM, Mail)
└── presentation/      # NestJS @Controller, WebSocket gateways, guards, decorators, DTO mapping
```

*(Smaller modules omit `application/` when repository orchestration is minimal.)*

### 5.2 Immutable Domain Entities & Copy-on-Write

- Entities use **private constructors** with static factories: `create(...)` for new aggregates and `fromPlain(...)` / `loadFromDb(...)` for validated rehydration.
- Serialization goes through `toPlain()`.
- Updates are expected to happen through domain methods returning new instances (`withX()`, e.g., `permalink.withSlug(...)`, `presentationConfig.withElementDesign(...)`, `withPatch(...)`) rather than bypassing domain invariants with field-level `$set` updates in repositories.
- Repositories accept domain entities and persist via `save(...)` or `update(...)`.

> **Note:** A few aggregates (such as `Passport`, `Template`, and `BulkImportRun`) also expose tracked in-place transition helpers (`publish()`, `archive()`, `restore()`, `recordItemOutcome()`) alongside immutable factories so callers can accumulate `ChangeTracker` events before persisting.

### 5.3 Generic Repository Layer & Schema Versioning

Located in `apps/main/src/lib/repositories.ts`:

- `save(domainObject, docModel, schemaVersion, fromPlain, ValidationSchema?, options?)` — upserts by `_id`, validates with Zod if supplied, stamps `_schemaVersion`, and participates in optional Mongoose `ClientSession` transactions.
- `findOne` / `findOneOrFail` (throws `NotFoundInDatabaseException`) / `findByIds`.
- `findPageByCursor` / `findAllByOrganizationId` — **cursor-based pagination** sorted by `{ createdAt: -1, _id: -1 }`, encoding `{ createdAt, id }` as base64url cursors via `Pagination` and returning `PagingResult<T>` with optional `totalCount`.
- Draft status filtering accounts for legacy `_schemaVersion: "1.0.0"` documents without an explicit `lastStatusChange`.

### 5.4 Asset Administration Shell (AAS) Modeling (`apps/main/src/aas/`)

open-dpp implements a rich IEC 63278 AAS domain model:

- **`Environment` vs. `ExpandedEnvironment`**:
  - `Environment` stores lightweight **ID references only** (`assetAdministrationShells[]`, `submodels[]`, `conceptDescriptions[]`).
  - `ExpandedEnvironment` holds the **fully hydrated object graph**, reconstructed via `ExpandedEnvironment.fromEnvironment(...)` which validates that every referenced ID exists (throwing `ValueError` otherwise).
  - Multi-entity saves/loads run inside MongoDB replica-set transactions.
- **Visitor Pattern (`IVisitor<ContextT, R>` in `aas/domain/visitor.ts`)**:
  - Covers all 24 AAS node types (shell, asset information, administrative info, key, qualifier, reference, concept description, extension, specific asset ID, resource, embedded data spec, submodel, and all submodel elements).
  - Concrete visitors: `JsonVisitor`, `ModifierVisitor`, `ValueModifierVisitor`, `ValueVisitor`, and `TableRowCopyVisitor`.
- **Submodel Element Registry (`submodel-registry.ts` & `register-submodel-element-classes.ts`)**:
  - Maps `KeyTypesType` to domain classes exposing `fromPlain` for 11 submodel element types:
    `AnnotatedRelationshipElement`, `Blob`, `Entity`, `File`, `MultiLanguageProperty`, `Property`, `Range`, `ReferenceElement`, `RelationshipElement`, `SubmodelElementCollection`, and `SubmodelElementList`.
- **Table Extensions (`aas/domain/submodel-base/table/`)**:
  - `TableExtension`, `NestedTableExtension`, `TableExtensable`, and `TableRowCopyVisitor` support structured tabular DPP data (rows, columns, column groups, reordering, moving columns to groups).
- **Interface Segregation (`aas/presentation/aas.endpoints.ts`)**:
  - Shared AAS endpoint contracts split into: `IAasReadEndpointsWithOrganizationId`, `IAasCreateEndpoints`, `IAasModifyEndpoints`, and `IAasDeleteEndpoints` — implemented consistently across Passports and Templates controllers.
- **Versioned Export / Import Migration Pipeline (`aas/infrastructure/serialization/`)**:
  - `aas-export-v1.schema.ts` through `aas-export-v5.schema.ts` with `ParseWithMigration(...)`:
    - `v1.0 → v2.0`: Injects default AAS `Security` policies for submodels onto shells.
    - `v2.0 → v3.0`: Schema bump.
    - `v3.0 → v4.0`: Migrates submodel link structures via `migrateSubmodelLinks`.
    - `v4.0 → v5.0`: Schema bump to current `aasExportSchemaJsonLatest`.
  - `extract-media-ids.ts` extracts referenced media identifiers during serialization/export.

### 5.5 Digital Product Document Lifecycle

Both **`Passport`** and **`Template`** implement `IDigitalProductDocument` and `IDigitalProductDocumentStatusChangeable`, sharing lifecycle rules in `apps/main/src/digital-product-document/domain/digital-product-document-status.ts`:

```mermaid
stateDiagram-v2
    [*] --> Draft : Created
    Draft --> Published : Publish
    Draft --> Archived : Archive
    Draft --> [*] : Delete (Draft only)
    Published --> Archived : Archive
    Archived --> Draft : Restore (if previousStatus = Draft)
    Archived --> Published : Restore (if previousStatus = Published)
```

Invariants enforced in domain functions:

- Only `Draft` documents can be **published** (`publishDpp`).
- An already `Archived` document cannot be **archived** again (`archiveDpp`).
- Only `Archived` documents with a non-null, non-archived `previousStatus` can be **restored** (`restoreDpp`).
- Editing is permitted on `Draft` and `Published`; deleting is limited to `Draft`.

### 5.6 Activity History & Domain Change Tracking

`apps/main/src/activity-history/` implements an event-sourced-style audit trail for AAS & document mutations:

- Trackable aggregates (`Passport`, `Template`, `Environment`) carry a `ChangeTracker` instance (`withTracking()`).
- Mutations emit typed **Change Events** (registered via `register-change-event-classes.ts`), including: submodel added/deleted/moved/reference changes, submodel element added/deleted/moved, property/file/reference/language-text value changes, table row/column/group operations, policy added/modified/deleted, default thumbnails modified, and status changes.
- Change events map to persistent **Activity** records (registered via `register-activity-classes.ts`) stored in MongoDB (`activity.schema.ts`).

### 5.7 Exception Handling (`@open-dpp/exception`)

Domain code throws framework-agnostic errors from `@open-dpp/exception` (`ValueError`, `NotFoundError`, `ForbiddenError`, `NotSupportedError`, `NotFoundInDatabaseException`). Global NestJS exception filters registered in `main.ts` translate them to HTTP responses:

- `NotFoundInDatabaseExceptionFilter`
- `NotFoundExceptionFilter`
- `ValueErrorFilter`
- `ForbiddenExceptionFilter`
- `SocketIoExceptionFilter` (for WebSocket `ChatGateway`)

---

## 6. Backend Module Catalog (`apps/main`)

All modules wired in `apps/main/src/app.module.ts` plus supporting modules/directories:

| Module / Directory | Primary Responsibility | Key Controllers / Gateways | Mongoose Schemas |
| :--- | :--- | :--- | :--- |
| `aas` | Core IEC 63278 AAS domain, visitors, submodel registry, table extensions, ABAC security, serialization v1–v5 | Shared contracts (`aas.endpoints.ts`) used by `passports`/`templates` | `environment`, `asset-administration-shell`, `submodel`, `concept-description`, `administration.information`, `language.text` |
| `passports` | Concrete product passports (lifecycle, AAS endpoints, export/import, activities, template linking) | `PassportController` | `passport.schema.ts` |
| `templates` | Reusable DPP templates (lifecycle, AAS endpoints, blueprint for creating passports) | `TemplateController` | `template.schema.ts` |
| `digital-product-document` | Shared lifecycle state machine (`Draft`/`Published`/`Archived`), status decorators, base schema | Shared service/decorators | `digital-product-document.schema.ts`, `digital-product-document-status-change-db.schema.ts` |
| `activity-history` | Audit trail of AAS, table, policy & status changes (`ChangeTracker`, Activity & ChangeEvent registries) | Exposed via passport/template endpoints | `activity.schema.ts` |
| `unique-product-identifier` | Internal UPIs + manufacturer-supplied GS1 identities (GTIN/batch/serial) & public GS1 resolver | `UniqueProductIdentifierController`, `PassportUniqueProductIdentifierController`, `Gs1IdentityController`, `Gs1ResolverController` | `unique-product-identifier.schema.ts` |
| `permalink` | `open-dpp` and `gs1-link` permalinks with immutable `publishedUrl` once published | `PermalinkController` | `permalink.schema.ts` |
| `presentation-configurations` | Per-passport/template rendering overrides (`elementDesign` & `defaultComponents` maps) | `PresentationConfigurationController` | `presentation-configuration.schema.ts` |
| `branding` | Instance-level and organization-level branding + custom logo endpoint | `BrandingController` | `branding.schema.ts` |
| `bulk-import` | CSV/Excel/JSON file parsing, JSONata mapping configs, resumable batch import runs & product linking | `BulkImportConfigController`, `BulkImportFileParserController`, `BulkImportRunController` | `bulk-import-config`, `bulk-import-run`, `bulk-import-run-item`, `bulk-import-product-link` |
| `media` | S3/RustFS file upload/streaming, `file-type` checks, `sharp` WebP conversion, ClamAV validation, storage aggregation | `MediaController` | `media.schema.ts` |
| `analytics` | Passport page views & time-series metric aggregations | `PassportMetricController` | `passport-metric.schema.ts` |
| `traceability-events` | Extensible supply-chain event storage (`OPEN_DPP`, `OPENEPCIS`, `UNTP`) | `TraceabilityEventsController` | `traceability-event.document.ts` |
| `ai` / `ai/ai-configuration` | LangGraph ReAct agent, Mistral LLM integration, per-org AI config (`AiModule` + `AiConfigurationModule`), MCP client adapter, Socket.IO chat | `AiConfigurationController`, `ChatGateway` | `ai-configuration.schema.ts` |
| `mcp` | Internal MCP server exposing `product-passport-tool` over SSE | `@rekog/mcp-nest` endpoints (`/api/v2/sse`, `/api/v2/messages`) | — |
| `identity/auth` | Better Auth provider, sessions, global `AuthGuard`, `WebsocketAuthGuard`, optional OAuth Provider | `AuthController`, `OAuthProviderController` | `session.schema.ts` (+ Better Auth Mongo collections) |
| `identity/users` | User profiles, global roles (`admin`, `user`, `anonymous`), preferred language | `UsersController` | `user.schema.ts` |
| `identity/accounts` | Links between Users and auth method secrets (password) | Managed via Better Auth | `account.schema.ts` |
| `identity/organizations` | Multi-tenant orgs, members (`owner` / `member`), invitations, slug-as-id hook, active-org gate | `OrganizationsController` | `organization`, `member`, `invitation` |
| `identity/api-keys` | User-minted API keys (`opendpp_` prefix, rate-limited 100 req/min) | `ApiKeysController` | `api-key.schema.ts` |
| `identity/email-change-requests` | Standing email change authorization with revoke guarantee & localized verification | `RevokeEmailChangeController` | `email-change-request.schema.ts` |
| `policy` | Per-org quotas & caps (`PolicyGuard`, `LimitEvaluatorService`, `PolicyService`) | `PolicyController` | `policy`, `limit`, `quota` |
| `instance-settings` | Admin-configurable toggles (signup, org creation, permalink base URL) with env lock overrides | `InstanceSettingsController` | `instance-settings.schema.ts` |
| `email` | Nodemailer sender + MJML/Handlebars templates (`en` & `de`) | Internal service | — |
| `status` | Anonymous health/version endpoint (reads `APP_VERSION` or `package.json`) | `StatusController` (`/api/v*/status`) | — |
| `open-api-docs` | Zod-to-OpenAPI 3.1.0 spec builder & Swagger UI setup | Mounted at `/api` when `OPEN_DPP_BUILD_API_DOC=true` | — |
| `common` | `CorrelationIdMiddleware`, `CorrelationIdService`, `LoggerMiddleware`, decorators, throttler helpers | Global middleware | — |
| `database` | `generateMongoConfig` (URI or host/port/user/pass; random UUID DB per test suite) | — | — |
| `pagination` / `lib` / `time` / `fixtures` | Cursor pagination, generic repo helpers, date/error helpers | — | — |

---

## 7. Key Technical Deep Dives & Data Flows

### 7.1 Authentication, Authorization, OAuth Provider & Multi-Tenancy

`AuthGuard` is registered globally as an `APP_GUARD` in `AppModule`, followed by `PolicyGuard`.

#### Credential Precedence in `AuthGuard`

1. **API Key** (`x-api-key` or `X-API-KEY`): Prefix `opendpp_`, stores prefix + 4 chars for display masking, rate-limited to **100 requests / minute** via `@better-auth/api-key`. Sessions are disabled for API keys (`enableSessionForAPIKeys: false`); the guard synthesizes a per-request `AuthMethod.API_KEY` session.
2. **OAuth Access Token** (`Authorization: Bearer <token>`): Evaluated **only** when `OPEN_DPP_OAUTH_PROVIDER_ENABLED=true` and no API key header is present. Synthesizes an `AuthMethod.OAUTH` session; rejected if the referenced user no longer exists.
3. **Browser Session Cookie** (`better-auth.session_token`): Looked up against Better Auth MongoDB session store (`AuthMethod.SESSION`).

#### Route Opt-In / Opt-Out Decorators

- `@AllowAnonymous()` — public route.
- `@OptionalAuth()` — attaches session if present, allows anonymous access otherwise.
- `@SessionOnly()` — rejects API keys and OAuth tokens; requires browser cookie session.
- `@UserHasRole([...])` / `@MemberHasRole([...])` — enforces global user role or organization member role.
- Anonymous bypass paths (for SSE/MCP transport handshake): `/api/v2/sse` and `/api/v2/messages`.

#### Multi-Tenancy & Authorization Layers

- **Organization context**: Passed via `X-OPEN-DPP-ORGANIZATION-ID` header. For non-auth routes, `AuthGuard` verifies membership via `MembersRepository` and attaches `request.member`.
- **Organization slug invariant**: Better Auth's internal `slug` is automatically set to the Organization's `id` (`assignOrganizationSlugAsId` hook) so organization names never need to be unique.
- **One-time admin bootstrap**: `ensureAdminSeeded` creates the admin from `OPEN_DPP_AUTH_ADMIN_USERNAME` / `PASSWORD` **only when zero admin users exist** in MongoDB, preventing resurrection after an admin changes their email.
- **Revocable Email Change**: Uses a standing `EmailChangeRequest` document checked in Better Auth `user.update.before` (`guardEmailChangeUpdate`) and completed in `user.update.after` (`completeVerifiedEmailChange`). Revoking deletes the authorization so even clicking an unexpired verification link cannot complete the change.
- **Optional OAuth Provider (Identity Provider Mode)**: When enabled, `@better-auth/oauth-provider` + `jwt` plugin turn open-dpp into an OAuth/OIDC server for **exactly one** operator-configured Trusted Client (`cachedTrustedClients`, skipping consent). Public client/consent CRUD and `/token` management endpoints are explicitly locked down via `OAUTH_PROVIDER_DISABLED_PATHS` (returning 404). `OPEN_DPP_URL` must use `https://` (or loopback `http://`).
- **AAS Field-Level ABAC (`AasAbility`)**: Evaluates `Permission` rules (`Allow`) against hierarchical `IdShortPath` paths, recursively falling back to parent paths (`object.getParentPath()`) when no explicit rule matches a leaf element.
- **CASL (`@open-dpp/permission`)**: Provides organization-level `CREATE` / `READ` / `UPDATE` / `DELETE` ability definitions.

### 7.2 API Versioning, Routing, Body Limits & OpenAPI

- **Supported API versions** (`packages/dto/src/api-version.dto.ts`): `v1` and `v2` (`LatestApiVersionDto = "2"`, `LatestApiVersionWithPrefixDto = "v2"`).
- **URI Versioning**: `app.enableVersioning({ type: VersioningType.URI, defaultVersion: AllApiVersions })` under global prefix `api`.
- **Unversioned redirect**: Requests matching `/api/*` without `/api/swagger` or `/api/v<N>` receive a **308 Permanent Redirect** to `/api/v1/...`.
- **GS1 Resolver exclusion**: `gs1/v1/01/:gtin[...]` routes are mounted with `VERSION_NEUTRAL` and excluded from both the `/api` global prefix and the dev Vite proxy.
- **Body size middleware** (`apps/main/src/body-handler.ts`):
  - Skips `/api/auth/*` (handled directly by Better Auth).
  - Applies `OPEN_DPP_JSON_LIMIT_DEFAULT` (default `10mb`) to standard routes.
  - Applies `OPEN_DPP_JSON_LIMIT_INTEGRATION` (default `50mb`) to `/integration/*` routes.
  - Formats `413 Payload Too Large` and `400 Invalid JSON payload` responses consistently.
  - Sets `50mb` URL-encoded limit for `/media/upload-dpp-file/:upi`.
- **OpenAPI 3.1.0** (`apps/main/src/open-api-docs/`): Generated directly from Zod schemas via `zod-openapi`. Served at `/api` (JSON at `/api.json`) when `OPEN_DPP_BUILD_API_DOC=true`, or exported offline via:
  ```bash
  pnpm --filter @open-dpp/main export-api-doc
  ```

### 7.3 GS1 Digital Link Resolution & Permalinks

Zero-dependency GS1 helpers live in `packages/dto/src/unique-product-identifiers/gs1/gs1-digital-link.ts` (shared by both backend and frontend) with AI tables generated via `pnpm run gen:gs1`.

- **Supported Keys**:
  - GTIN (`01`): manufacturer-supplied (open-dpp never mints GS1 IDs), accepts GTIN-8/12/13/14, validates **mod-10 check digit**, normalized and zero-padded to **GTIN-14**.
  - Optional Batch/Lot (`10`) and Serial (`21`): restricted to GS1 **CSET-82**, max 20 characters; RFC 3986 dot-segments (`.` and `..`) are explicitly rejected to prevent URL path-collapse spoofing.
  - Optional Data Attributes (type `'D'` in `GS1_AI_TABLE`): sorted lexicographically by AI, RFC 3986 percent-encoded (including `!'()*`), and capped at `GS1_DATA_ATTRIBUTE_MAX_LENGTH = 90` **before** regex evaluation to guard against catastrophic backtracking (ReDoS).
- **Resolver Endpoints** (`Gs1ResolverController`):
  - `GET /gs1/v1/01/:gtin`
  - `GET /gs1/v1/01/:gtin/10/:batch`
  - `GET /gs1/v1/01/:gtin/21/:serial`
  - `GET /gs1/v1/01/:gtin/10/:batch/21/:serial`
  - Resolves via `Gs1IdentityService` and issues HTTP `302 Found` redirect to the public presentation URL, forwarding unrecognized query parameters.
- **Permalink Entity** (`apps/main/src/permalink/domain/permalink.ts`):
  - Two kinds: `open-dpp` (slug-based) and `gs1-link` (bound to a `uniqueProductIdentifierId` and optional `gs1DataAttributes`).
  - Once `publishedUrl` is set via `withPublishedUrl(...)`, it becomes **strictly immutable**; `slug`, `baseUrl`, `presentationConfigurationId`, and `gs1DataAttributes` are locked against further edits.

### 7.4 AI Assistant & MCP (Model Context Protocol) Architecture

open-dpp embeds both an **MCP Server** and an **MCP Client** inside `apps/main`, enabling role-scoped conversational querying over any product passport.

```mermaid
sequenceDiagram
    participant UI as Browser (Vue 3 + socket.io-client)
    participant GW as ChatGateway (/api/v2/ai-socket)
    participant CS as ChatService
    participant Pol as PolicyService
    participant LLM as ChatMistralAI (LangGraph ReAct Agent)
    participant MCPC as McpClientService (@langchain/mcp-adapters)
    participant MCPS as McpServerModule (/api/v2/sse & /messages)
    participant PP as PassportService + AAS Security

    UI->>GW: emit("userMessage", { msg, permalink })
    Note over GW: WebsocketAuthGuard (@OptionalAuth)
    GW->>CS: askAgent(msg, upiUuid, user, member)
    CS->>Pol: enforce(orgId, [AI_TOKEN_QUOTA])
    alt Quota Exceeded
        Pol-->>CS: utilization error
        CS-->>GW: QuotaExceededError
        GW-->>UI: emit("limitError", { code: "QUOTA_EXCEEDED" })
    else Allowed & AI enabled for org
        CS->>MCPC: getTools({ user, member })
        MCPC->>MCPS: Connect w/ x-user-role & x-member-role headers
        CS->>LLM: createReactAgent + system prompt w/ <passportId>
        LLM->>MCPS: invoke "product-passport-tool"({ passportId })
        MCPS->>PP: getExpandedProductPassport(passportId)
        PP-->>MCPS: expandedPassport.toExportPlain(SubjectAttributes)
        MCPS-->>LLM: Permission-filtered AAS JSON
        LLM-->>CS: Final assistant answer + usage_metadata
        CS->>Pol: incrementQuota(orgId, AI_TOKEN_QUOTA, total_tokens)
        CS-->>GW: reply string
        GW-->>UI: emit("botMessage", reply)
    end
```

Key details:

- **MCP bootstrap**: On startup (`main.ts`), `McpClientService.connect()` connects to `http://localhost:<OPEN_DPP_PORT>/api/v2/sse` (with retry: up to 5 attempts, 2 s delay). **If this loopback connection fails, the server closes and exits with status 1.**
- **Per-organization toggle**: AI is enabled/configured per organization (`AiConfiguration`), using the shared `OPEN_DPP_MISTRAL_API_KEY` (temperature `0`).
- **Currently supported provider/model** (per `AiService` & `docs/guides/ai.md`): Mistral (`codestral-latest`).

### 7.5 Bulk Import Pipeline

Located in `apps/main/src/bulk-import/`:

1. **Parsing** (`bulk-import-file-parser.controller.ts`): Supports **CSV** (`csv-parser.ts`), **Excel** (`excel-parser.ts` via `xlsx`), and **JSON** (`json-parser.ts`).
2. **Transformation** (`json-transformer.ts` & `field-mapping.ts`): Saved `BulkImportConfig` entities store declarative field mappings compiled into **JSONata** expressions. Dot-separated path segments are backtick-quoted (e.g., `` `Produkt-ID` ``) so hyphenated or non-identifier column names are treated as literal field lookups rather than arithmetic expressions.
3. **Execution & Resumability** (`bulk-import-run.ts`):
   - Tracks `totalCount`, `succeededCount`, `failedCount`, timestamps, and the executing user's `SubjectAttributes` (`userRole`, `memberRole`).
   - Run states: `Pending` → `Running` → `Completed` | `CompletedWithErrors` | `Interrupted`.
   - `startOrResume(items)` supports resuming interrupted runs by re-processing only pending `BulkImportRunItem` rows and reconciling counters.
   - `BulkImportProductLink` maps external product identifiers to created/updated passports for idempotent updates.

### 7.6 Traceability Events

Documented in `apps/main/src/traceability-events/EVENTS.md`:

```text
TraceabilityEventWrapper (id, type, source, eventJsonData, createdAt, updatedAt)
├── OpenepcisEvent   (type: OPENEPCIS, validated against openepcis-schema.json)
├── UntpEvent        (type: UNTP, validated against untp-digital-traceability-event.json)
└── OpenDppEvent     (type: OPEN_DPP, schemaVersion: v1_0_0, subType)
    ├── ItemCreatedEventData                  (ITEM_CREATED)
    └── UniqueProductIdentifierCreatedEventData (UNIQUE_PRODUCT_IDENTIFIER_CREATED)
```

*(Note: `EVENTS.md` still refers to the older `OPENEPCIS_V3_0` label; the live enum in `traceability-event-type.enum.ts` defines `OPENEPCIS`, `UNTP`, and `OPEN_DPP`.)*

### 7.7 Media Storage & Upload Security Pipeline

Located in `apps/main/src/media/`:

1. **Optional Virus Scan** (`VirusScanFileValidator`): When `OPEN_DPP_CLAMAV_URL` is configured, uploaded files are POSTed to `${OPEN_DPP_CLAMAV_URL}/scan`. Infected files on disk are deleted immediately. When unset, a startup warning is logged and scanning is skipped.
2. **Content Sniffing** (`file-type`): Detects true MIME type & extension from magic bytes (`fileTypeFromBuffer`), rejecting unrecognized files.
3. **Image Optimization** (`sharp`): Any `image/*` upload is automatically transcoded to **WebP (quality 85)**.
4. **Object Storage**: Stored in S3-compatible RustFS (using the `minio` JS client SDK) under structured paths (`product-passport-files/<upi>/<dataFieldId>` or UUIDs) with versioning enabled.
5. **Quota Tracking**: `calculateOrganizationStorageUsage(organizationId)` aggregates `$sum: "$size"` across `MediaDoc` records for `MEDIA_STORAGE_LIMIT`.

### 7.8 Policies, Quotas & Resource Limits

Defined in `apps/main/src/policy/domain/policy-rules.ts` and `packages/dto/src/policy/policy.dto.ts`. **A limit value of `0` means unlimited.**

| Policy Key | Type | Reset Period | Default Env Var | Description |
| :--- | :--- | :--- | :--- | :--- |
| `AI_TOKEN_QUOTA` | `quota` | `month` | `OPEN_DPP_DEFAULT_AI_TOKEN_QUOTA` | Monthly AI token allowance |
| `MEDIA_STORAGE_LIMIT` | `limit` | — | `OPEN_DPP_DEFAULT_MEDIA_STORAGE_CAP` | Media storage cap in MB |
| `PASSPORT_CREATE_LIMIT` | `limit` | — | `OPEN_DPP_DEFAULT_MODEL_CREATE_CAP` | Maximum models/passports created |
| `ORGANIZATION_MEMBER_LIMIT` | `limit` | — | `OPEN_DPP_DEFAULT_ORGANIZATION_MEMBER_CAP` | Maximum members per organization |

Enforced declaratively on controllers via `@Policy(...)` + global `PolicyGuard` (throws `LimitExceededException`), and imperatively in `ChatService` for token consumption.

### 7.9 Presentation Configurations & Branding

- **`PresentationConfiguration`** (`apps/main/src/presentation-configurations/domain/presentation-configuration.ts`): Immutable copy-on-write entity attached to a Passport or Template. Stores:
  - `elementDesign`: `Map<IdShortPath, PresentationComponentName>` for per-element UI component overrides.
  - `defaultComponents`: `Map<KeyTypesType, PresentationComponentName>` for fallback component types.
  - Helpers `moveElementDesign(oldPath, newPath)` and `deleteElementDesign(path)` cascade path renames/deletes to descendants while avoiding prefix collisions (`A.B` won't match `A.BC`).
  - `withPatch(patch, ability)` checks `Permissions.Edit` per path via `AasAbility` before applying mutations.
- **`Branding`** (`apps/main/src/branding/`): Supports both organization-level branding (`GET/PUT /branding`) and anonymous instance-level branding/logo (`GET /branding/instance`, `GET /branding/instance/logo`, optionally overridden via `OPEN_DPP_INSTANCE_BRANDING`).

### 7.10 Observability, Middleware & Transactional Email

- **`CorrelationIdMiddleware`**: Applied to `*`; preserves incoming `x-correlation-id` or generates a UUIDv4, stores it in `CorrelationIdService`, and echoes it on responses.
- **`LoggerMiddleware`**: Applied to `*`; logs HTTP method, URL, status, IP, user agent, and duration (scaling severity: `error` for `>=500`, `warn` for `>=400`, `debug` otherwise).
- **Structured Logging**: Controlled by `OPEN_DPP_LOG_FORMAT` (`"plain"` default or `"json"` for log aggregation pipelines via NestJS `ConsoleLogger`).
- **Transactional Emails** (`apps/main/src/email/`): Handlebars compiles MJML templates and shared partials (`_head.mjml`, `_header.mjml`) — injecting `${OPEN_DPP_URL}/api/branding/instance/logo` as `logoUrl` — then converts them via `mjml2html` (`email-verify`, `invite-user-to-organization`, `email-change-verification`, `email-change-notification`, `email-change-completed`, `base-text-and-link`) with English and German (`-de.mjml`) variants, sent via Nodemailer.

---

## 8. Frontend Architecture (`apps/client`)

### Bootstrap Sequence (`apps/client/src/main.ts` & `src/const.ts`)

1. **Runtime Config Resolution**: `const.ts` reads `import.meta.env.VITE_API_ROOT`; if absent (production container), it performs top-level `await fetch("/config.json")` generated by `docker/startup.sh` to set `API_URL`, `AGENT_SERVER_URL`, `ANALYTICS_URL`, `MEDIA_SERVICE_URL`, `AGENT_WEBSOCKET_URL`, and `VIEW_ROOT_URL`.
2. **Plugins**: Initializes Pinia 3, `vue-i18n` (loading `en`/`de` + localized Zod v4 error maps), and PrimeVue 4 with `OpenDppPreset` (Aura theme, `#6BAD87` / `#00965E` primary palette, light mode enforced).
3. **Session & Tenant Hydration**: Calls `authClient.getSession()`. If signed in, fetches `/users/me` (applying user's `preferredLanguage`), loads organizations, and selects `activeOrganizationId` (falling back to the first organization or `null`).
4. **Router Mount**: Attaches Vue Router 5, awaits `router.isReady()`, and mounts `#app`.

### Auth Client & API Client

- **`src/auth-client.ts`**: `createAuthClient` from `better-auth/vue` targeting `${API_URL}/v2/auth`, extended with `inferAdditionalFields` (`firstName`, `lastName`, `name`, `preferredLanguage`, org `image`), `genericOAuthClient`, `organizationClient`, `apiKeyClient`, and `adminClient`.
- **`src/lib/api-client.ts`**: Instantiates `OpenDppClient` from `@open-dpp/api-client` wrapping `dpp`, `agentServer`, `analytics`, `media`, and `status` clients.

### Route Organization (`apps/client/src/router/`)

Modular route definitions in `src/router/routes/`: `auth.ts`, `organizations.ts`, `passports/passports.ts`, `templates/templates.ts`, `unique-product-identifiers/unique-product-identifiers.ts`, `permalinks.ts`, `presentation/presentation.ts`, `bulk-import.ts`, `media.ts`, `analytics.ts`, `integrations.ts`, and `admin.ts`.

- Global `beforeEach` guard handles auth redirects (`resolveAuthRedirect`), page loading state (skipping query-only changes), and syncing `:organizationId` URL params into `useIndexStore`.
- `scrollBehavior` avoids jumping to top on query-only updates (drawers, pagination cursors).

### Pinia Stores (`apps/client/src/stores/`)

- `index.ts` (selected organization & app-level context)
- `user.ts` (session & `/users/me`)
- `organizations.ts` (org list, switching, members)
- `passport.ts` (active passport / AAS editor state)
- `presentation-configuration.ts` (layout/component design state)
- `media.ts` (uploads & asset selection)
- `analytics.ts` (metrics & time-series queries)
- `ai-agent.ts` & `ai.integration.ts` (Socket.IO chat & org AI config)
- `language.ts`, `layout.ts`, `notification.ts`, `status.ts`, `error.handling.ts`, `http-codes.ts`

### Internationalization (`apps/client/src/translations/`)

- Supports **English (`en-US.json`)** and **German (`de-DE.json`)** with matching **Zod v4** localized validation messages (`zod.de-DE.json` and `zod-vue-i18n/locales/v4/en.json`).
- Initial locale reads `localStorage` (`open-dpp-local-last-language`) then `navigator.language`, and syncs to the user's persisted `preferredLanguage` on sign-in and save.

---

## 9. Shared Workspace Packages (`packages/*`)

| Package | Version | Visibility | Key Exports & Responsibilities |
| :--- | :--- | :--- | :--- |
| `@open-dpp/dto` | `6.1.1` | **Public (npm)** | Single source of truth for Zod schemas & TS types: AAS elements/enums/security, passports, templates, lifecycle statuses, permalinks, presentation configs, bulk import, analytics, organizations, users, API keys, OAuth continue DTOs, policies, activity history, `ApiVersionsDto` (`v1`/`v2`), and zero-dep **GS1 Digital Link** helpers & AI table. |
| `@open-dpp/api-client` | `6.1.1` | **Public (npm)** | Typed Axios client (`OpenDppClient`) exposing namespaces: `dpp` (`aas`, `branding`, `presentationConfigurations`, `organizations`, `oauthProvider`, `templates`, `permalinks`, `policies`, `uniqueProductIdentifiers`, `users`, `digitalProductDocument`, `integrations`), `agentServer` (`aiConfiguration`), `analytics` (`passportMetric`), `media`, and `status`. Supports `setApiKey()` and `setActiveOrganizationId()`. |
| `@open-dpp/env` | `6.1.1` | Private | Zod `envSchema`, `validateEnv`, `NumericEnvKeys`, `TrustedClientEnv` parser, NestJS `EnvModule` & `EnvService`. |
| `@open-dpp/exception` | `6.1.1` | Private | Domain errors (`ValueError`, `NotFoundError`, `ForbiddenError`, `NotSupportedError`), NestJS HTTP filters, `SocketIoExceptionFilter`, `ZodValidationPipe`, `parseOrThrow`. |
| `@open-dpp/permission` | `6.1.1` | Private | CASL `MongoAbility` helpers (`defineAbilitiesForAuthContext`, `hasPermission`, `PermissionAction`, `OrganizationSubject`). |
| `@open-dpp/testing` | `6.1.1` | Private | `fishery` factories generating schema-valid test fixtures for AAS, security, passports, templates, permalinks, GS1 attributes, UPIs, invitations, and activities. |

---

## 10. Domain Glossary

Summarized from [`CONTEXT.md`](./CONTEXT.md):

| Term | Definition |
| :--- | :--- |
| **User** | A person who can sign in (distinct from Organizations, Profile, and Accounts). |
| **Account** | A User's link to an authentication method holding its secret (currently password; extensible to external IdPs). |
| **Profile** | User-editable subset of their account: name and preferred language (email changes use the Email Change Request flow). |
| **Email Change Request** | Standing authorization for a User to move to a new email (at most one active per User). |
| **Revoke** | Cancelling an outstanding Email Change Request so completion is *guaranteed* impossible even if the verification link is clicked later. |
| **Preferred Language** | User's chosen UI language (`en` / `de`), persisted on the User and mirrored to the browser locale. |
| **OAuth Provider** | Optional mode where open-dpp acts as identity provider & authorization server for one Trusted Client. |
| **Trusted Client** | The single operator-configured external app allowed to use open-dpp as its OAuth Provider (consent skipped; cannot be modified by Users). |
| **Member** | A User's link to an Organization with role `owner` or `member`. |
| **Owner** | Privileged Member role; only Owners can change roles or remove other Members (cannot remove self or other Owners without demotion). |
| **Organization Slug** | Better Auth's internal alias, always equal to the Organization's `id`, never user-chosen or exposed in the API. |

---

## 11. Environment & Configuration Reference

Derived directly from `packages/env/src/env.ts` (`envSchema`). Variables marked **Required** cause startup validation failure if missing.

### Common & Server

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `NODE_ENV` | No | — | Runtime mode (`production` disables Vite proxy & enables Better Auth rate limiting) |
| `OPEN_DPP_PORT` | No | `3000` | HTTP port (`0–65535`) |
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
| `OPEN_DPP_MONGODB_URI` | Conditional | — | Full MongoDB connection URI (e.g., `mongodb://mongodb:27017/?replicaSet=rs0`) |
| `OPEN_DPP_MONGODB_HOST` | Conditional | — | Hostname (`localhost`/`127.0.0.1` enables `directConnection`) |
| `OPEN_DPP_MONGODB_PORT` | Conditional | — | Port (`0–65535`) |
| `OPEN_DPP_MONGODB_USER` | Conditional | — | Username |
| `OPEN_DPP_MONGODB_PASSWORD` | Conditional | — | Password |
| `OPEN_DPP_MONGODB_DATABASE` | No | `"management"` | Database name (overridden to `test-<uuid>` in `NODE_ENV=test`) |

### Object Storage (S3 / RustFS) & Virus Scanning

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `OPEN_DPP_S3_ENDPOINT` | **Yes** | — | S3/RustFS host (e.g., `rustfs` or `localhost`) |
| `OPEN_DPP_S3_PORT` | **Yes** | — | S3 API port (e.g., `9000`) |
| `OPEN_DPP_S3_SSL` | **Yes** | — | `"true"` or `"false"` (strict boolean string) |
| `OPEN_DPP_S3_ACCESS_KEY` | **Yes** | — | Access key |
| `OPEN_DPP_S3_SECRET_KEY` | **Yes** | — | Secret key |
| `OPEN_DPP_S3_DEFAULT_BUCKET` | No | `"open-dpp"` | Bucket for passport/media files (`.env.example` sets `"dpp"`) |
| `OPEN_DPP_S3_PROFILE_PICTURE_BUCKET` | No | `"open-dpp-profile-pictures"` | Bucket for org/profile pictures (`.env.example` sets `"profile-pictures"`) |
| `OPEN_DPP_CLAMAV_URL` | No | — | Full HTTP(S) URL incl. port for ClamAV REST service; empty/unset disables virus scanning |

### AI

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `OPEN_DPP_MISTRAL_API_KEY` | No | — | Mistral AI API key (required to use the AI passport assistant) |

### Mail (SMTP / Mailpit)

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `OPEN_DPP_MAIL_HOST` | **Yes** | — | SMTP host |
| `OPEN_DPP_MAIL_PORT` | **Yes** | — | SMTP port |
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

## 12. Deployment, Docker & Local Development

### Multi-Stage Production `Dockerfile`

1. **Stage `build` (`node:25-slim`)**: Installs `pnpm@latest-11`, copies workspace manifests, installs dependencies with `--frozen-lockfile` + BuildKit cache mount, runs `pnpm build`, and produces a pruned production deploy bundle with `pnpm deploy --filter=@open-dpp/main --prod ./prod/main`.
2. **Stage `production` (`node:25-slim`)**: Copies backend `dist/`, `package.json` (version fallback if `APP_VERSION` build arg is empty), `apps/main/public`, pruned `node_modules`, frontend `apps/client/dist` into `/app/dist/client/dist`, and `docker/startup.sh`. Exposes port `3000`.

### Startup Entrypoint (`docker/startup.sh`)

Validates `OPEN_DPP_URL`, `OPEN_DPP_FRONTEND_ROOT`, and `OPEN_DPP_BACKEND_MAIN`, writes runtime `${OPEN_DPP_FRONTEND_ROOT}/config.json`, then launches `node "${OPEN_DPP_BACKEND_MAIN}"`.

### Compose Stacks

| Service | `docker-compose.yml` (Example Full Stack) | `docker-compose.dev.yml` (Local Dev Backing Services) |
| :--- | :--- | :--- |
| App | `ghcr.io/open-dpp/open-dpp:${VERSION:-latest}` (port `3000`) | Run on host via `pnpm run dev` |
| MongoDB | `mongo:7.0` (`--replSet rs0`, auto-initiated via healthcheck) | `mongo:7` (`--replSet rs0`, `--keyFile /etc/mongo/mongo_keyfile`, auth enabled, `mongo-init` container) |
| Object Storage | `rustfs/rustfs:1.0.0-rc.6` + `rustfs-init` (`rustfs/rc:v0.1.36`) creating versioned buckets (console on `9001`) | Same RustFS + `rustfs-init`, also exposing S3 API port (`${OPEN_DPP_S3_PORT}:9000`) |
| Email | `axllent/mailpit:latest` (UI on `8025`) | Same + SMTP exposed on `8026:1025` with configurable auth |

> **Why RustFS?** Both Compose files explicitly note that **RustFS** (`Apache-2.0`, single multi-arch container with object versioning and `/health/ready`) replaced MinIO after MinIO's community edition was archived and images were removed from Docker Hub in 2025.

### Common Developer Commands

```bash
# Quick full-stack tryout (example Compose deployment)
./scripts/setup.sh
# App: http://localhost:3000 | Mailpit: http://localhost:8025 | RustFS Console: http://localhost:9001

# Local development (copy .env.dev.example -> .env.dev first)
pnpm install
make dev                          # starts MongoDB rs0, RustFS, Mailpit
pnpm run dev                      # starts backend (3000) + frontend (5173) via Turborepo
pnpm run dev:main                 # backend only

# Builds & Type checks
pnpm run build                    # all packages & apps
pnpm run build:main               # backend only
pnpm run build:docs               # VitePress docs

# Linting & Formatting
pnpm run lint                     # oxlint
pnpm run lint:fix                 # oxlint --fix
pnpm run format:check             # oxfmt --check .
pnpm run format                   # oxfmt --write .

# Code generation
pnpm run gen:gs1                  # regenerates GS1 AI tables in packages/dto

# Tests
pnpm run test                     # all unit/integration tests
pnpm run test:main                # backend Jest
pnpm run test:client              # frontend Vitest
pnpm run test:api-client          # API client tests
pnpm run test:e2e                 # Playwright E2E (UI mode: test:e2e:ui)

# Single test execution
cd apps/main && NODE_OPTIONS=--experimental-vm-modules pnpm exec jest path/to/file.spec.ts
cd apps/client && pnpm exec vitest run src/path/to/file.spec.ts
```

---

## 13. Deploying to Render with MongoDB Atlas

This step-by-step guide deploys **open-dpp** directly from a **GitHub** repository as a **Docker Web Service** on **[Render](https://www.render.com)** connected to **[MongoDB Atlas](https://cloud.mongodb.com/v2)**.

> [!WARNING]
> open-dpp validates **all** MongoDB, S3, SMTP, and Auth variables on boot (`packages/env/src/env.ts`). The container **will exit immediately** if any required S3 or SMTP variable is missing — even if you only intend to evaluate the UI. Provision MongoDB Atlas, S3 storage, and SMTP **before** triggering the final deploy.

### 13.1 Deployment Architecture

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

### 13.2 Prerequisites & External Service Requirements

| Requirement | Notes |
| :--- | :--- |
| **GitHub account & repo** | Your repository (or fork of `open-dpp/open-dpp`) containing the root [`Dockerfile`](./Dockerfile) and [`docker/startup.sh`](./docker/startup.sh). |
| **Render account** | Free tier sleeps after inactivity and has only 512 MB RAM (tight for NestJS + Sharp + LangChain + Docker build). **Recommended:** **Standard (2 GB RAM)**, or at least **Starter** (always-on) for small tests. Keep **Instance Count = `1`** (see Section 13.7). |
| **MongoDB Atlas account** | [cloud.mongodb.com/v2](https://cloud.mongodb.com/v2). Even the **M0 Free** tier is a replica set, so multi-document transactions work out of the box. |
| **S3-compatible object storage** | **Required.** Render has no built-in S3 service. Examples: Hetzner Object Storage, Cloudflare R2, AWS S3, Backblaze B2, or a self-hosted RustFS instance. |
| **SMTP email provider** | **Required.** Render blocks outbound SMTP port `25`. Use **port `587` (STARTTLS)** with providers like Brevo, Resend SMTP, Postmark, or Mailgun. |
| **Mistral AI API key** | *Optional* at runtime (`packages/env/src/env.ts` marks `OPEN_DPP_MISTRAL_API_KEY` optional; needed only when enabling the AI passport chat). |
| **ClamAV REST scanner** | *Optional.* When unset, file uploads are accepted unscanned and a startup warning is logged. Requires ~1–2 GB RAM if deployed separately. |

### 13.3 Step 1: Set Up MongoDB Atlas

1. Log in to **[MongoDB Atlas](https://cloud.mongodb.com/v2)** and create or select a **Project**.
2. Click **Create → Cluster** and provision a cluster (an **M0 Free** cluster works for testing; **M10+** is recommended for production backups and dedicated throughput).
   - Pick the Atlas cloud region **closest to your Render service region** (for example, both in Frankfurt/EU Central) to keep transaction latency low.
3. Under **Security → Database Access**, click **Add New Database User**:
   - Choose **Password** authentication.
   - Give the user a dedicated username (e.g., `open_dpp_app`) and a strong password.
   - Assign **Built-in Role**: `Read and write to any database` (or restrict to your specific database `open-dpp` with `readWrite`).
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

### 13.4 Step 2: Set Up S3-Compatible Object Storage

open-dpp uses the `minio` JS client SDK (`apps/main/src/media/infrastructure/media.service.ts`) to talk to any S3-compatible service.

1. Create **two private buckets** *before* deploying (the app never creates buckets itself and needs no public-read policy because downloads are proxied by the backend):
   - `open-dpp` (for passport files & media — matches `OPEN_DPP_S3_DEFAULT_BUCKET`)
   - `open-dpp-profile-pictures` (for organization/profile pictures — matches `OPEN_DPP_S3_PROFILE_PICTURE_BUCKET`)
   - Object versioning is optional (when enabled, upload version IDs are stored in media metadata).
2. Create an **Access Key** and **Secret Key** with object read, write, and delete permissions on both buckets.
3. Note your provider's endpoint values (do **not** include `https://` in `OPEN_DPP_S3_ENDPOINT`):

| Provider | `OPEN_DPP_S3_ENDPOINT` | `OPEN_DPP_S3_PORT` | `OPEN_DPP_S3_SSL` | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Hetzner Object Storage** | `nbg1.your-objectstorage.com` | `443` | `"true"` | Best match: `MediaService` hardcodes `region: "nbg1"`. |
| **Cloudflare R2** | `<account-id>.r2.cloudflarestorage.com` | `443` | `"true"` | Accepts arbitrary signing region; S3 API credentials created under **R2 → Manage R2 API Tokens**. |
| **AWS S3** | `s3.<region>.amazonaws.com` | `443` | `"true"` | Note hardcoded `region: "nbg1"` in `MediaService` — verify signing compatibility if your bucket is not in a region accepting it. |

### 13.5 Step 3: Set Up SMTP Email Delivery

open-dpp sends verification, password-reset, email-change, and organization invitation emails via Nodemailer (`apps/main/src/email/email.service.ts`).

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
> Use **port `587`**, not `25` or `465`. Render blocks outbound port `25`, and `EmailService.setupTransporter()` does not set `secure: true` explicitly (which Nodemailer expects for port `465` implicit TLS).

### 13.6 Step 4: Generate Secrets

Run locally to generate a cryptographically strong auth secret:

```bash
openssl rand -hex 32
```

Save this value for `OPEN_DPP_AUTH_SECRET`.

> [!CAUTION]
> **Do not rotate `OPEN_DPP_AUTH_SECRET` casually** after enabling the OAuth Provider: `jwks` private keys in MongoDB are encrypted with it. Changing the secret requires deleting documents in the `jwks` collection and forces re-login on any Trusted Client.

Also decide your initial **one-time bootstrap admin** credentials (`OPEN_DPP_AUTH_ADMIN_USERNAME` as an email address and `OPEN_DPP_AUTH_ADMIN_PASSWORD`). They are applied only when zero `admin` users exist in MongoDB.

### 13.7 Step 5: Create the Render Web Service from GitHub

1. Sign in to **[Render](https://www.render.com)** and click **New → Web Service**.
2. Choose **Build and deploy from a Git repository** and connect your GitHub account.
3. Select your `open-dpp` repository and configure the service:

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
| **Instances** | **`1`** | In-process Better Auth rate limits, Socket.IO gateway (no Redis adapter), and loopback MCP client expect a single process. |
| **Health Check Path** | `/api/v2/status` | Anonymous endpoint returning status & version (same probe used in `.github/workflows/e2e.yml`). |
| **Auto-Deploy** | **On Commit** | Rebuilds automatically on push to `main`. |

> **Do not click Deploy yet** if your UI lets you add environment variables first — otherwise move right into Step 6 before the first deploy completes.

### 13.8 Step 6: Configure Environment Variables on Render

Open **Environment** in your Render Web Service settings and add the variables below:

#### Required Variables

| Key | Value / Example |
| :--- | :--- |
| `PORT` | `3000` *(tells Render which port to route traffic & health checks to)* |
| `OPEN_DPP_PORT` | `3000` *(must match `PORT`! Used by NestJS and the loopback MCP client)* |
| `OPEN_DPP_URL` | `https://open-dpp.onrender.com` *(exact bare origin — no trailing slash or path; see Step 7)* |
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

#### Recommended Production Variables

| Key | Value / Example | Notes |
| :--- | :--- | :--- |
| `OPEN_DPP_LOG_FORMAT` | `json` | Structured logs in Render log viewer. |
| `OPEN_DPP_AUTH_ADMIN_USERNAME` | `admin@yourdomain.com` | One-time bootstrap admin email (must pair with password). |
| `OPEN_DPP_AUTH_ADMIN_PASSWORD` | `<strong-password>` | One-time bootstrap admin password. |
| `OPEN_DPP_INSTANCE_SIGNUP_ENABLED` | `false` | Optional: lock down public self-signup. |
| `OPEN_DPP_INSTANCE_ORGANIZATION_CREATION_ENABLED` | `false` | Optional: restrict org creation to admins only. |
| `OPEN_DPP_BUILD_API_DOC` | `false` | Set `true` only if you want Swagger UI mounted at `/api`. |

#### Optional Feature Variables

| Key | Value / Example | Notes |
| :--- | :--- | :--- |
| `OPEN_DPP_MISTRAL_API_KEY` | `<your-mistral-key>` | Enables the per-organization AI passport assistant. |
| `OPEN_DPP_PERMALINK_BASE_URL` | `https://dpp.yourdomain.com/p` | Custom default base URL for published permalinks. |
| `OPEN_DPP_CLAMAV_URL` | `http://<private-clamav-host>:9000` | Deploy `ajilaag/clamav-rest` as a Render Private Service (1–2 GB RAM). |
| `OPEN_DPP_DEFAULT_MODEL_CREATE_CAP` | `0` | `0` = unlimited passports per org. |
| `OPEN_DPP_DEFAULT_AI_TOKEN_QUOTA` | `0` | `0` = unlimited monthly AI tokens per org. |
| `OPEN_DPP_DEFAULT_MEDIA_STORAGE_CAP` | `0` | `0` = unlimited media storage (MB) per org. |
| `OPEN_DPP_DEFAULT_ORGANIZATION_MEMBER_CAP` | `0` | `0` = unlimited members per org. |
| `OPEN_DPP_OAUTH_PROVIDER_ENABLED` | `false` | If `true`, also set `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URIS`, and ensure `OPEN_DPP_URL` is `https://`. |

> [!IMPORTANT]
> `NODE_ENV=production` is already baked into the [`Dockerfile`](./Dockerfile). Do **not** override `OPEN_DPP_BACKEND_MAIN` or `OPEN_DPP_FRONTEND_ROOT` on Render.

### 13.9 Step 7: Two-Pass `OPEN_DPP_URL` Setup & First Deploy

Because `docker/startup.sh` writes `${OPEN_DPP_URL}/api` into `config.json` on every container start and Better Auth uses `OPEN_DPP_URL` as its sole `baseURL` / `trustedOrigins`:

1. **First Deploy:** Trigger **Create Web Service** (or **Manual Deploy → Deploy latest commit**).
2. Copy the assigned Render URL (e.g., `https://open-dpp-a1b2.onrender.com`), **or** attach a custom domain under **Settings → Custom Domains** and wait for TLS provisioning.
3. If your actual origin differs from what you entered in Step 6, update `OPEN_DPP_URL` to the **exact bare origin** (for example, `https://dpp.yourdomain.com` — **no trailing slash**, no `/api`, no path).
4. Click **Save Changes** (Render automatically restarts/redeploys with the new `config.json`).
5. **Tighten Atlas Network Access:** Copy Render's outbound IPs into MongoDB Atlas (**Network Access**) and remove `0.0.0.0/0` if you used it temporarily.

### 13.10 Step 8: Post-Deploy Verification Checklist

1. **Inspect Render Logs** — confirm all of these appear without errors:
   - `Runtime configuration generated:` with the exact `API_URL: https://<your-domain>/api`
   - `Admin Account created` *(first boot only, when admin env pair is set)*
   - `Auth initialized`
   - `Connected to MCP server: http://localhost:3000/api/v2/sse`
   - *(Expected if ClamAV is unset)* `OPEN_DPP_CLAMAV_URL is not set — uploaded files are not virus-scanned`
2. **Verify Health Endpoint**:
   ```bash
   curl -i https://<your-domain>/api/v2/status
   ```
   Expect HTTP `200 OK` with JSON containing the running version (`6.1.1`).
3. **Browser Smoke Tests**:
   - Open `https://<your-domain>` and confirm the SPA loads cleanly with no `config.json` or CORS errors in DevTools.
   - Sign in with `OPEN_DPP_AUTH_ADMIN_USERNAME` / `OPEN_DPP_AUTH_ADMIN_PASSWORD`.
   - Create an organization, invite a test email (verifies **SMTP**).
   - Create a template + passport and upload an image (verifies **MongoDB transactions** + **Sharp WebP** + **S3 upload/download proxy**).
   - Publish a passport and open its public permalink / GS1 link (`https://<your-domain>/gs1/v1/01/<gtin>`).
   - *(If `OPEN_DPP_MISTRAL_API_KEY` is set)* Enable AI Integration for the org and send a chat message to verify the **Socket.IO** (`/api/v2/ai-socket`) + **MCP** loopback flow.

### 13.11 Optional: Declarative `render.yaml` Blueprint Snippet

To manage the service as Infrastructure-as-Code, save a file like this as `render.yaml` at your repo root (replace placeholder values; secrets marked `sync: false` are entered securely in the Render Dashboard):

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
        sync: false # e.g. https://dpp.yourdomain.com
      - key: OPEN_DPP_LOG_FORMAT
        value: json
      - key: OPEN_DPP_MONGODB_URI
        sync: false # mongodb+srv://.../open-dpp?retryWrites=true&w=majority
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

### 13.12 Troubleshooting Common Render & Atlas Issues

| Symptom | Root Cause | Fix |
| :--- | :--- | :--- |
| `Environment is not properly configured` on boot | Missing or malformed env var (e.g., `OPEN_DPP_URL` has a trailing slash, boolean isn't literal `"true"`/`"false"`, or missing S3/SMTP key) | Compare logs against Section 11 & 13.8; fix the exact reported Zod field path. |
| Health check timeout / `No open ports detected` | `PORT` and `OPEN_DPP_PORT` mismatch | Set **both** `PORT=3000` and `OPEN_DPP_PORT=3000` (or both to the same port). |
| `MongoServerSelectionError` / connection timeout | Atlas IP allowlist blocks Render, or password has unencoded special characters | Add Render Outbound IPs in Atlas Network Access and URL-encode special characters in `OPEN_DPP_MONGODB_URI`. |
| Writes land in `test` database on Atlas | Database name omitted from `OPEN_DPP_MONGODB_URI` | Add `/open-dpp` before `?` in `OPEN_DPP_MONGODB_URI`. |
| `Bucket does not exist` on upload | S3 buckets were not pre-created, or wrong bucket name/key | Create both buckets (`OPEN_DPP_S3_DEFAULT_BUCKET`, `OPEN_DPP_S3_PROFILE_PICTURE_BUCKET`) before uploading. |
| S3 signature / region error | Strict S3 endpoint rejects hardcoded `region: "nbg1"` in `MediaService` | Use an S3-compatible service accepting it (e.g., Hetzner `nbg1`, Cloudflare R2) or adjust `region` in `apps/main/src/media/infrastructure/media.service.ts`. |
| Emails never send / SMTP hangs | Used blocked port `25`, or port `465` implicit TLS without `secure: true` | Switch to **port `587` (STARTTLS)** and verify SMTP credentials & sender domain. |
| Sign-in fails with invalid origin / CSRF error | `OPEN_DPP_URL` does not match browser address bar origin | Set `OPEN_DPP_URL` to exact `https://<domain>` (no trailing slash) and redeploy. |
| `MCP connect failed` crash at startup | Loopback SSE connection to `http://localhost:${OPEN_DPP_PORT}/api/v2/sse` failed | Confirm `OPEN_DPP_PORT` matches the bound port and the container has enough RAM to finish startup cleanly. |
| Build or runtime OOM kill | Free tier (512 MB) exhausted by NestJS/Sharp/LangChain or Vite/TypeScript build | Upgrade Render Web Service plan to **Standard (2 GB RAM)**. |

---

## 14. Testing Strategy, Code Quality & CI/CD

### Testing Architecture

- **Backend (`apps/main`)**: Uses **Jest 30 + `@swc/jest`**. Global setup boots a single **`MongoMemoryReplSet`** (providing real replica-set transactions) exposed via `OPEN_DPP_MONGODB_URI`. Each suite creates a NestJS `TestingModule` using `generateMongoConfig`, which assigns an isolated `test-<uuid>` database name so suites never collide. Helpers include `createAasTestContext()` and `ignoreIds()`.
- **Frontend (`apps/client`)**: Uses **Vitest 4** with `jsdom`, `@vue/test-utils`, and `@testing-library/vue`.
- **E2E (`apps/e2e`)**: **Playwright** with `120s` timeout and projects:
  - `setup` (`auth.setup.ts`) → saves authenticated storage state to `playwright/.auth/user.json`.
  - `chromium` (locale `de-DE`, depends on `setup`, ignores `account/`).
  - `firefox` & `webkit`.
  - `account` (self-contained Chromium specs under `tests/account/` — each test mints a disposable verified user and reads real verification emails from Mailpit's HTTP API on port `8025`).
  - Domain specs cover: bulk import lifecycle/config/interruption, GS1 resolver, permalink CRUD, publish freeze, UPI CRUD, big-number presentation, API keys, profile editing/language, and email-change request/revoke/verify flows.

### GitHub Actions Workflows (`.github/workflows/`)

| Workflow | Trigger | Key Jobs & Guards |
| :--- | :--- | :--- |
| **`build.yml`** | Push (`main`, `v*`), PRs, dispatch | **1. `lint`** (`oxlint` + `oxfmt --check`)<br>**2. `changeset`** (PRs must include a `.changeset/*.md` file unless Renovate/dependency PR)<br>**3. `test`** (`pnpm build`, build `@open-dpp/testing`, `pnpm test:ci`)<br>**4. `build-and-push`** (multi-arch `linux/amd64` + `linux/arm64` native runners, derives `APP_VERSION` from `apps/main/package.json` + `+sha.<short>` on non-tags)<br>**5. `merge`** (creates multi-arch manifest list on `ghcr.io/open-dpp/open-dpp`)<br>**6. `trigger-demo-deploy`** (`repository_dispatch` `deploy-demo` to `open-dpp/cloud-deployment` on `main`) |
| **`e2e.yml`** | Push (`main`), PRs, dispatch | Generates `docker/mongo_keyfile` (`0400`, uid `999`), starts `docker-compose.dev.yml`, waits for `mongo-init` & `rustfs-init`, builds workspace, boots Vite (`5173`) + backend (`3000`, `NODE_ENV` intentionally unset to avoid Better Auth 3 req/10s rate limiter), probes `/api/v2/status`, runs Playwright (`setup`, `chromium`, `account`), uploads report artifact |
| **`release.yml`** | Push (`main`) | Checks npm registry to **guard against burned npm versions** (published then unpublished), runs `changesets/action` to open release PR or publish `@open-dpp/dto` & `@open-dpp/api-client`, pushes repo-wide `v<version>` tag, triggers versioned `build.yml` run |
| **`docs.yml`** | Push (`docs`, `main`), dispatch | Builds VitePress site (`pnpm --filter ./docs docs:build`) and deploys `docs/.vitepress/dist` to GitHub Pages |

---

## 15. Documentation Drift & Notable Implementation Details

During source-code analysis, the following discrepancies and subtle behaviors were identified and are documented accurately here:

1. **Outdated references in `CLAUDE.md` & root `package.json`**:
   - Root `package.json` still lists `test:aas` (`./packages/aas`) and `test:auth` (`./packages/auth`), even though both now reside inside `apps/main/src/aas` and `apps/main/src/identity/auth`.
   - `CLAUDE.md` omits many active backend modules (`bulk-import`, `digital-product-document`, `activity-history`, `analytics`, `branding`, `instance-settings`, `permalink`, `presentation-configurations`, `traceability-events`, `unique-product-identifier`, `mcp`, `status`) and references `items.service.spec.ts` as a Mongo test pattern.
2. **API Version Default Redirect**: While `LatestApiVersionDto` is `"2"` (`/api/v2`), the redirect middleware in `apps/main/src/main.ts` sends unversioned `/api/*` requests via HTTP `308` to `/api/v1/*`.
3. **CORS Origin**: `apps/main/src/main.ts` currently hardcodes `origin: "http://localhost:5173"` for `app.enableCors(...)` (fine for same-origin production serving and local dev proxy, relevant if deploying SPA on a separate origin).
4. **S3 Client SDK**: The backend uses the `minio` JS client SDK (`^8.0.7`) to communicate with the S3-compatible **RustFS** server, with `region: "nbg1"` hardcoded in `MediaService`.
5. **E2E `NODE_ENV` Constraint**: Running E2E against `NODE_ENV=production` triggers Better Auth's built-in rate limiter (3 requests / 10 s per IP on auth endpoints), which is why CI leaves `NODE_ENV` unset during Playwright runs.
6. **Optional Security/AI Services**: Both `OPEN_DPP_MISTRAL_API_KEY` (AI chat) and `OPEN_DPP_CLAMAV_URL` (upload virus scanning) are optional; the application runs without them, logging a warning when ClamAV is unset.
7. **Stale label in `traceability-events/EVENTS.md`**: The doc mentions `OPENEPCIS_V3_0`, whereas `traceability-event-type.enum.ts` defines `OPENEPCIS`, `UNTP`, and `OPEN_DPP`.
8. **AI key required vs. optional discrepancy**: `docs/reference/configuration.md` marks `OPEN_DPP_MISTRAL_API_KEY` as required (`Yes`), whereas `packages/env/src/env.ts` defines it as `.optional()`.
9. **SMTP TLS configuration**: `EmailService.setupTransporter()` passes `{ host, port, auth }` to Nodemailer without an explicit `secure` option, so port `587` (STARTTLS) works out of the box while port `465` (implicit TLS) does not.

---

## 16. Additional Resources & Contributing

- **Quick Start & Official Docs**: <https://docs.open-dpp.de> (source in [`docs/`](./docs))
- **Contributing Guide**: [`CONTRIBUTING.md`](./CONTRIBUTING.md) (open an issue before large changes; PRs modifying workspace packages require a changeset)
- **Releasing Guide**: [`RELEASING.md`](./RELEASING.md)
- **Domain Glossary**: [`CONTEXT.md`](./CONTEXT.md)
- **Traceability Events Reference**: [`apps/main/src/traceability-events/EVENTS.md`](./apps/main/src/traceability-events/EVENTS.md)
- **License**: GNU Lesser General Public License v3.0 (`LGPL-3.0-only`) — see [`LICENSE`](./LICENSE)
