# Thriftly — Secondhand Marketplace, Real-Time Auctions & Escrow Platform

[![Production CI Quality Gates](../../actions/workflows/ci.yml/badge.svg)](../../actions/workflows/ci.yml)

**Thriftly** is a full-stack second-hand and vintage marketplace built with a **Spring Boot 3.5.12** modular monolith, a **Next.js 16.4.6** editorial web application, and an **Expo / React Native** mobile client. It combines **Buy-Now** listings, **Real-Time Auctions (STOMP WebSocket)**, **Live Commerce (Agora RTC)**, **Escrow Wallet Payments (PayOS)**, **1-to-1 Real-Time Chat**, and **Logistics Tracking (GHN)**.

**Live Web Demo:** https://thrift-swap.vercel.app/

---

## Engineering Highlights

- **Server-Authoritative Escrow & Ledger Integrity:** Centralized ledger commands (`WalletService`) with PostgreSQL `CHECK` constraints (`balance >= 0`, `held_balance >= 0`), deterministic multi-wallet lock ordering to prevent deadlocks, and atomic escrow hold, release, and dispute refund transitions.
- **Idempotent PayOS Payment Flow:** Server-created `PaymentIntent` entities with optimistic locking (`@Version`) and HMAC-verified PayOS webhooks (`/api/v1/payment/payos/webhook`), strictly decoupling browser redirects from wallet crediting.
- **Real-Time Bidding & Concurrency Control:** Live auction rooms over STOMP WebSocket (`/ws/auction`) with pessimistic database locking (`FOR UPDATE`), automatic anti-sniping extensions, and deposit tracking (`auction_deposits`).
- **Production-Grade Session & API Security:** Redis-backed Spring Sessions (`HttpOnly` cookie `THRIFTLY_SESSION`), session fixation rotation, idle/absolute timeouts, single/all-device logout, cookie-backed CSRF (`XSRF-TOKEN` / `X-XSRF-TOKEN`), Bucket4j rate limiting, and REST/WebSocket ownership checks.
- **Editorial Luxury UI/UX:** Warm Ivory (`#F5F2EC`) and Deep Forest Green (`#244C3A`) design system across marketing and marketplace routes, responsive mobile bottom navigation, `framer-motion` animations with `MotionConfig reducedMotion="user"`, and Vietnamese typography (`Playfair Display`, `Be Vietnam Pro`, `Inter`).
- **Automated Quality & Security Gates:** GitHub Actions pipeline running Trivy repository/container scans, Testcontainers integration tests (PostgreSQL & Redis), ArchUnit architecture checks, Vitest, ESLint, TypeScript, and non-root Docker builds.

---

## System Architecture

```text
Browser (Next.js 16) / Mobile (Expo 57)
  │
  ▼ HTTPS + HttpOnly Session Cookie + X-XSRF-TOKEN + WebSocket (STOMP)
Spring Boot 3.5.12 API (Modular Monolith: core + features)
  ├── Spring Security 6 (Redis Session, CSRF, CORS, Bucket4j Rate Limiting)
  ├── Real-Time Engine (STOMP /ws/auction, 1-to-1 Chat, After-Commit Notifications)
  ├── Domain & Ledger Services (Auction, Order, Escrow Wallet, Voucher, Dispute)
  ├── PostgreSQL 15+ (Source of Truth + Flyway Migrations V1–V5)
  ├── Redis 7+ (Session Store + Safe Read-Model Cache with Outage Fallback)
  └── External Integrations (PayOS, GHN Logistics, Cloudinary, Agora RTC, Groq/OpenAI)
```

---

## Tech Stack

### Backend (`/backend`)
- **Runtime & Framework:** Java 17, Spring Boot 3.5.12 (Modular Monolith: `core`, `features`)
- **Database & Migrations:** PostgreSQL 15+, Spring Data JPA / Hibernate (`ddl-auto: validate`), Flyway (`V1`–`V5`)
- **Session & Caching:** Redis 7+, Spring Session Data Redis, Spring Cache
- **Security:** Spring Security 6, Redis Sessions, Cookie CSRF, Bucket4j 8.3.0
- **Real-Time & Integrations:** Spring WebSocket (STOMP), PayOS Java SDK 2.0.1, Cloudinary, Google API Client, Spring Mail, Springdoc OpenAPI
- **Observability & Testing:** Spring Boot Actuator (`/actuator/health/liveness`, `/actuator/health/readiness`, `/actuator/prometheus`), JUnit 5, Testcontainers 1.21.4 (PostgreSQL & Redis), ArchUnit 1.3.0

### Web Frontend (`/frontend`)
- **Framework:** Next.js 16.4.6 (App Router, Turbopack, `output: 'standalone'`), React 19.2.4, TypeScript 5
- **Styling & UI:** Tailwind CSS v4, shadcn + `@base-ui/react`, Lucide Icons, Framer Motion 12, `Playfair Display` / `Be Vietnam Pro` / `Inter`
- **Data & Real-Time:** TanStack React Query 5, Axios (`withCredentials` + `X-XSRF-TOKEN`), React Hook Form + Zod, `@stomp/stompjs`, Agora RTC React SDK, Recharts
- **Testing & Docs:** Vitest 5, ESLint 9, TypeScript (`tsc --noEmit`), Storybook 10

### Mobile App (`/mobile`)
- **Framework:** React Native 0.86.3, Expo ~57, Expo Router, TypeScript
- **Data & Real-Time:** TanStack React Query 5, Axios (cookie + `X-XSRF-TOKEN`), `@stomp/stompjs`, Expo Secure Store, Lucide React Native

---

## Repository Structure

```text
thriftly/
├── .github/workflows/ci.yml   # GitHub Actions CI pipeline (Trivy, Maven, Next.js, Docker)
├── backend/                   # Spring Boot 3.5.12 API, Flyway migrations (V1–V5), Dockerfile
├── frontend/                  # Next.js 16.4.6 web app, Vitest tests, Storybook, Dockerfile
├── mobile/                    # Expo / React Native mobile app
├── docs/
│   ├── AI_KNOWLEDGE_BASE.md   # Business logic & architecture reference
│   └── production/            # Hardening roadmap, runbooks, env contract, launch checklist
└── docker-compose.prod.yml    # Multi-container stack (PostgreSQL, Redis, Backend, Frontend)
```

---

## Local Development Guide

### Prerequisites
- **Java 17** (Temurin or compatible JDK)
- **Node.js 22 LTS** (or `>= 20.19.0`) and `npm`
- **PostgreSQL 15+** on `localhost:5432`
- **Redis 7+** on `localhost:6379` (required for Spring Session)
- **Docker** (required for running Testcontainers-backed backend integration tests)

### 1. Database & Redis Setup
Create a PostgreSQL database named `thrift_auction`:

```sql
CREATE DATABASE thrift_auction;
```

Ensure Redis is running on `localhost:6379`. Flyway automatically runs migrations (`backend/src/main/resources/db/migration/V1__baseline.sql` through `V5`) on startup.

### 2. Backend (`http://localhost:8081`)
Copy the example environment file and configure local credentials:

```bash
cp backend/.env.example backend/.env
```

Start the Spring Boot server (`dev` profile on port `8081`; non-`prod` profiles seed sample categories, products, voucher `WELCOME2026`, and dev accounts):

```bash
# macOS / Linux
cd backend
./mvnw spring-boot:run
```

```powershell
# Windows (PowerShell)
cd backend
.\mvnw.cmd spring-boot:run
```

- **API Base URL:** `http://localhost:8081/api/v1`
- **Swagger UI (`dev` profile only):** `http://localhost:8081/swagger-ui.html`
- **WebSocket STOMP Endpoint:** `ws://localhost:8081/ws/auction`

### 3. Web Frontend (`http://localhost:3000`)
Copy the frontend environment template to `frontend/.env.local`:

```bash
cp frontend/.env.example frontend/.env.local
cd frontend
npm install --legacy-peer-deps
npm run dev
```

Open `http://localhost:3000`.

### 4. Mobile App (Expo)
```bash
cp mobile/.env.example mobile/.env
cd mobile
npm install
npx expo start
```

---

## Verification & Quality Gates

### Backend
Requires Docker running for PostgreSQL/Redis Testcontainers suites (`FlywayMigrationTests`, `ConcurrencyAndIdempotencyTests`, `LedgerInvariantTests`, `PerformanceAndCachingTests`, `ProductionReadinessTests`, `RedisSharedSessionIntegrationTests`):

```bash
cd backend
./mvnw clean test -B
```

### Frontend
```bash
cd frontend
npm ci --legacy-peer-deps
npm run lint
npm run typecheck
npm run test:run
npm run build
```

### Mobile
```bash
cd mobile
npm run lint
```

---

## Docker & Production Deployment

Production orchestration is defined in [docker-compose.prod.yml](docker-compose.prod.yml) (`db`, `redis`, `backend`, `frontend` running as non-root container users on port `8080` for backend and `3000` for frontend).

Before deploying:
1. Review [docs/production/ENVIRONMENT_VARIABLES.md](docs/production/ENVIRONMENT_VARIABLES.md) and provide all required secrets via your deployment environment (never commit `.env` or `.env.local`).
2. Validate the Compose configuration:
   ```bash
   docker compose --env-file <production-env> -f docker-compose.prod.yml config --quiet
   ```
3. Follow [docs/production/DEPLOYMENT_AND_MIGRATION_RUNBOOK.md](docs/production/DEPLOYMENT_AND_MIGRATION_RUNBOOK.md) and [docs/production/LAUNCH_CHECKLIST.md](docs/production/LAUNCH_CHECKLIST.md).

---

## CI/CD Pipeline (GitHub Actions)

Workflow [.github/workflows/ci.yml](.github/workflows/ci.yml) runs on `push` to `main`, `master`, `release/*` and on `pull_request` to `main`, `master`:

1. **`repository-security-gate`**: Scans the repository filesystem with Trivy (`vuln,secret,misconfig`, failing on unfixed `CRITICAL`/`HIGH` findings).
2. **`backend-gate`**: Runs `./mvnw clean test -B` on Java 17 (Temurin), packages the production JAR, and uploads `thriftly-backend-jar`.
3. **`frontend-gate`**: Runs `npm ci --legacy-peer-deps`, `npm run lint`, `npm run typecheck`, `npm run test:run`, and `npm run build` on Node.js 22.
4. **`container-scan-gate`**: After the three gates pass, builds both `backend/Dockerfile` and `frontend/Dockerfile` with Buildx and scans both images with Trivy (`CRITICAL`/`HIGH`).

---

## Documentation Index

- [docs/AI_KNOWLEDGE_BASE.md](docs/AI_KNOWLEDGE_BASE.md) — Core business flows and engineering rules
- [docs/production/ROADMAP.md](docs/production/ROADMAP.md) — Production hardening roadmap (Phases 01–10)
- [docs/production/IMPLEMENTATION_STATUS.md](docs/production/IMPLEMENTATION_STATUS.md) — Phase implementation evidence and gate records
- [docs/production/ENVIRONMENT_VARIABLES.md](docs/production/ENVIRONMENT_VARIABLES.md) — Production environment and cookie/CORS contract
- [docs/production/SESSION_SECURITY.md](docs/production/SESSION_SECURITY.md) — Redis session, CSRF, and CORS security notes
- [docs/production/LAUNCH_CHECKLIST.md](docs/production/LAUNCH_CHECKLIST.md) — Production release gate checklist
