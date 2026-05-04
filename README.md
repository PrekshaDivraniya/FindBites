# GrubMap 🍽️
> Smart food discovery for Ahmedabad — search by dish, not just restaurant

## Stack
- **Backend:** .NET 10 (Clean Architecture)
- **Frontend:** Angular 18 (PWA + SSR)
- **Database:** PostgreSQL (Railway cloud)
- **Infra:** Docker, Vercel, Cloudflare

## Structure
- `/api` — .NET Clean Architecture backend
- `/web` — Angular PWA frontend  
- `/infra` — Docker and deployment config
- `/db` — SQL migrations and seed scripts

## Getting Started
1. Copy `.env.example` to `.env` and fill values
2. Run `docker compose -f infra/docker-compose.yml up --build`
3. API runs on http://localhost:5000
4. Web runs on http://localhost:4200