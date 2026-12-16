# KosmikPod — Cloud Container & AI Gateway Platform

Full-stack Proof-of-Concept cloud platform built with **Golang**, **React + Vite (TypeScript)**, **PostgreSQL**, and **Redis** — architected with clean separation between backend control-plane APIs and frontend SPA.

## Repositories

| Repository | Stack | Role |
| :--- | :--- | :--- |
| [**`backend-go`**](https://github.com/kosmikpod-deploy-container/backend-go) | Go 1.27, Chi, `pgx/v5`, `go-redis/v9`, JWT, Docker SDK | Control-plane REST API, JWT + Redis auth revocation, embedded SQL migrations, container & AI gateway services |
| [**`frontend-react`**](https://github.com/kosmikpod-deploy-container/frontend-react) | React 19, TypeScript, Vite 8, Tailwind CSS v4 | Pre-login cloud VPS showcase, galaxy auth experience, corporate dashboard UI |

---

## System Architecture

```text
  [frontend-react (Cloudflare Pages / Vite)]
                      |
                 HTTPS / REST
                      v
         [backend-go (Chi Modular Monolith)]
          ├── Auth (JWT HS256 + Redis Blacklist & Rate Limit)
          ├── Wallet & QRIS Sandbox (Sumopod API + Idempotent Webhook)
          ├── OpenAI-Compatible AI Gateway (Stage 4)
          └── Docker Container Runtime (Stage 5)
          /              |              \
         v               v               v
   [PostgreSQL 16]   [Redis 7]    [Docker Engine]
```

## Delivery Roadmap

- **Completed (Stages 0–3):** Infrastructure setup (`docker-compose.yml`), 6-table relational schema (`001_init.sql`), `/health` probes, JWT + Redis auth (`register`, `login`, `logout`, `me`), atomic wallet ledger & QRIS top-up integration (Sumopod Managed Payment Sandbox + Svix/Token webhook verification + local dev simulator), Orbit-inspired marketing showcase, galaxy login/register UI, and corporate dashboard + wallet pages, backed by GitHub Actions CI in both repositories.
- **Next Stages (4–5):** Multi-provider free-tier AI Gateway (`/v1/chat/completions`), and Docker SDK container deployment with live logs.
