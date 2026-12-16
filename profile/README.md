# KosmikPod — Cloud Container, QRIS Billing & AI Gateway Platform

Full-stack cloud control plane built with **Golang**, **React 19 + TypeScript + Vite 8**, **PostgreSQL 16**, **Redis 7**, and **Docker Engine** — engineered as a clean modular monolith backend + modern dark/light responsive frontend SPA.

## Repositories

| Repository | CI | Stack | Role |
| :--- | :--- | :--- | :--- |
| [**`backend-go`**](https://github.com/kosmikpod-deploy-container/backend-go) | [![Backend Go CI](https://github.com/kosmikpod-deploy-container/backend-go/actions/workflows/ci.yml/badge.svg)](https://github.com/kosmikpod-deploy-container/backend-go/actions/workflows/ci.yml) | Go 1.27, Chi v5, `pgx/v5`, `go-redis/v9`, JWT, Moby Docker SDK | Control-plane REST API, RBAC auth, ACID IDR ledger, QRIS webhook settlement, OpenAI-compatible AI Gateway (`/v1/*`), and hardened Docker container orchestrator |
| [**`frontend-react`**](https://github.com/kosmikpod-deploy-container/frontend-react) | [![Frontend React CI](https://github.com/kosmikpod-deploy-container/frontend-react/actions/workflows/ci.yml/badge.svg)](https://github.com/kosmikpod-deploy-container/frontend-react/actions/workflows/ci.yml) | React 19, TypeScript, Vite 8, Tailwind CSS v4 | Orbit-inspired showcase, Galaxy starfield auth, zero-FOUC Light/Dark/System theme dashboard, QRIS modal, AI Playground, Admin Console, and 1-click container manager |

---

## System Architecture

```text
          [frontend-react (Cloudflare Pages / Vite SPA)]
                                 |
                            HTTPS / REST
                                 v
                  [backend-go (Chi Modular Monolith)]
          ├── Auth & RBAC       (JWT HS256 + Redis Revocation & Rate Limit)
          ├── Admin Console     (/api/admin/overview -> Cross-Account Metrics)
          ├── Wallet & QRIS     (ACID IDR Ledger + Sumopod Webhook + Local Mock)
          ├── AI Gateway (/v1/*)(SHA-256 sk-kosmik-* Keys -> Groq / Gemini / OpenRouter)
          └── Docker Runtime    (Moby SDK + Cgroup Caps + Auto-Refund Compensation Saga)
                 /               |               \
                v                v                v
        [PostgreSQL 16]      [Redis 7]     [Docker Engine]
```

---

## Completed Engineering Milestones (Stages 0–5)

- **Stage 0–1 (Infrastructure & Schema):** Dockerized PostgreSQL 16 & Redis 7 (`docker-compose.yml`), embedded SQL migrations (`001_init.sql`, `002_user_roles.sql`), `/health` live probes, and GitHub Actions CI across both repositories.
- **Stage 2 (Authentication, RBAC & Corporate UI):** `bcrypt` password hashing, HMAC-SHA256 JWT + Redis logout blacklist, per-IP/email login throttling, `admin` & `user` role separation with idempotent seeding, Orbit-inspired floating navbar mega-menu, Galaxy starfield auth UI, and zero-FOUC Dark/Light/System theme engine.
- **Stage 3 (Wallet & QRIS Top-Up):** Atomic balance mutations via PostgreSQL `SELECT ... FOR UPDATE`, Sumopod Managed Payment QRIS integration, raw-body Svix/Token webhook verification, and interactive QR modal with auto-polling.
- **Stage 4 (OpenAI-Compatible AI Gateway):** Multi-provider `/v1/models` and `/v1/chat/completions` proxy supporting **Groq**, **Google Gemini**, and **OpenRouter** (plus local dev sandbox fallback), hashed `sk-kosmik-*` API key lifecycle, token billing (`402` pre-flight balance check), and Chat Playground UI.
- **Stage 5 (Docker SDK Container Deployment):** 1-click deployment of curated templates (`whoami`, `nginx`, `redis`, `n8n`) with CPU/RAM/PIDs resource isolation, dynamic localhost port binding, compensating auto-refund on failure, Start/Stop/Delete controls, and demultiplexed live container logs (`stdcopy`).
