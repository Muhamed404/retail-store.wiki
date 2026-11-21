<sub>PROJECT PLAN · PHASE 2 OF 9 · 7 – 18 Dec · DOCKER · COMPOSE · HARBOR</sub>

# Phase 2 · Docker

> [!NOTE]
> **Goal:** The whole shop runs with one command, and our images live in our own registry.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p2-dark.svg">
  <img src="images/roadmap-p2.svg" alt="Phase 2 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| Application source code only. | ✅ A small, non-root Docker image for each of the 5 services<br>✅ `docker-compose.yml`: 5 apps + 5 databases in the right order<br>✅ `.env.example` with every setting (real `.env` never committed)<br>✅ **Harbor**, our private registry, with TLS and a robot account |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#4](https://github.com/Muhamed404/retail-store/issues/4) | Dockerfile: ui (Java 21 Spring) | A · App & CI | 0.5–1 day | — |
| [#5](https://github.com/Muhamed404/retail-store/issues/5) | Dockerfile: cart (Java 21 Spring) | A · App & CI | 0.5–1 day | — |
| [#6](https://github.com/Muhamed404/retail-store/issues/6) | Dockerfile: orders (Java 21 Spring) | A · App & CI | 0.5–1 day | — |
| [#7](https://github.com/Muhamed404/retail-store/issues/7) | Dockerfile: catalog (Go 1.23) | A · App & CI | 0.5 day | — |
| [#8](https://github.com/Muhamed404/retail-store/issues/8) | Dockerfile: checkout (NestJS) | A · App & CI | 0.5 day | — |
| [#11](https://github.com/Muhamed404/retail-store/issues/11) | Ansible role: Harbor registry | B · Infra | 1–2 days | #10 |
| [#9](https://github.com/Muhamed404/retail-store/issues/9) | docker-compose.yml: full stack with databases | A · App & CI | 1–2 days | #4 #5 #6 #7 #8 |

Each issue has the full steps, files and check commands.

## In what order
The five Dockerfiles are independent — split them between the three of you. #11 Harbor runs in parallel (it only needs Phase 1). #9 Compose starts once the Dockerfiles are merged.

## The phase is done when you can show this
- [ ] `git clone` → `docker compose up -d --build` on a clean laptop → browse, add to cart, check out
- [ ] `docker exec <svc> id` shows a non-root user for all 5
- [ ] Push an image to Harbor from one machine and pull it on another, no `insecure-registries`

Show it to the whole team, then close the milestone.

## What you will learn
Multi-stage builds, layer caching, healthchecks, Compose dependencies, private registries and TLS.

---

| [[← Phase 1|Phase-1-Infrastructure]] | [[The plan|The-Plan]] | [[Phase 3 →|Phase-3-Kubernetes]] |
|:---|:---:|---:|
