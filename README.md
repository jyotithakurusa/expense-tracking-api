# Expense Tracking API

> Secure REST API for personal expense tracking with JWT auth, RBAC, and Swagger/OpenAPI documentation. Containerized and deployed on AWS.

**Status:** 🚧 Work in progress
**Tech stack:** TypeScript · Express · PostgreSQL · Docker · AWS EC2

---

## What it does

A backend service that lets users track personal expenses, categorize them, set monthly budgets, and view summary analytics. Designed to be a clean reference implementation of secure REST API best practices — auth, RBAC, validation, observability, and CI/CD — rather than just CRUD.

## Planned features

- [x] Project scaffolding
- [ ] User registration + JWT authentication
- [ ] Role-based access control (admin / user)
- [ ] Expense CRUD endpoints with validation
- [ ] Categories and monthly budgets
- [ ] Summary / analytics endpoints
- [ ] Swagger / OpenAPI auto-generated docs
- [ ] Dockerized local + production builds
- [ ] CI/CD via GitHub Actions
- [ ] Deployed on AWS EC2 behind Nginx

## Tech stack rationale

- **TypeScript + Express** — type-safe REST development with minimal overhead
- **PostgreSQL** — relational schema fits expenses + categories + users naturally
- **JWT + RBAC** — standard, stateless auth that scales horizontally
- **Docker** — reproducible local + production environments
- **AWS EC2 + Nginx** — simple, low-cost path to a real production deploy
- **GitHub Actions** — CI/CD without leaving the GitHub ecosystem

## How to run locally

```bash
git clone https://github.com/jyotithakurusa/expense-tracking-api.git
cd expense-tracking-api
docker compose up
```

## Roadmap

- v0.1 — Auth + basic expense CRUD
- v0.2 — RBAC + categories + budgets
- v0.3 — Analytics endpoints + Swagger
- v0.4 — Dockerized + CI/CD
- v1.0 — AWS EC2 production deploy

---

**Author:** Jyoti Thakur · [GitHub](https://github.com/jyotithakurusa) · jyotithakurusa@gmail.com
