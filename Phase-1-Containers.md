<sub>PROJECT PLAN · PHASE 1 OF 8 · 24 Nov – 4 Dec</sub>

# Phase 1 · Containers

> [!NOTE]
> **Goal:** The whole shop runs with one command on any laptop.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p1-dark.svg">
  <img src="images/roadmap-p1.svg" alt="Phase 1 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| The app code, but no way to package or run it. | ✅ A small, non-root Docker image for each of the 5 services<br>✅ `docker-compose.yml` that starts 5 apps + 5 databases in the right order<br>✅ `.env.example` with every setting; real `.env` never committed |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#4](https://github.com/Muhamed404/retail-store/issues/4) | Dockerfile: ui (Java 21 Spring) | A · App & CI | 0.5–1 day | — |
| [#5](https://github.com/Muhamed404/retail-store/issues/5) | Dockerfile: cart (Java 21 Spring) | A · App & CI | 0.5–1 day | — |
| [#6](https://github.com/Muhamed404/retail-store/issues/6) | Dockerfile: orders (Java 21 Spring) | A · App & CI | 0.5–1 day | — |
| [#7](https://github.com/Muhamed404/retail-store/issues/7) | Dockerfile: catalog (Go 1.23) | A · App & CI | 0.5 day | — |
| [#8](https://github.com/Muhamed404/retail-store/issues/8) | Dockerfile: checkout (NestJS) | A · App & CI | 0.5 day | — |
| [#9](https://github.com/Muhamed404/retail-store/issues/9) | docker-compose.yml: full stack with databases | A · App & CI | 1–2 days | #4 #5 #6 #7 #8 |

Each issue has the full steps, files and check commands.

## In what order
The five Dockerfiles are independent — split them between people. #9 (Compose) starts when they are merged. **At the same time, track B already starts Phase 2** (#10, #11).

## The phase is done when you can show this
- [ ] `git clone` → `docker compose up -d --build` on a clean laptop
- [ ] Open the shop → browse → add to cart → checkout → order appears
- [ ] `docker exec <svc> id` is not root for every service

Show it to the whole team at the end of the phase, then close the milestone.

## What you will learn
Docker multi-stage builds, layer caching, healthchecks, Compose dependencies.

---

| [[← Phase 0|Phase-0-Setup]] | [[The plan|The-Plan]] | [[Phase 2 →|Phase-2-Servers-and-CI]] |
|:---|:---:|---:|
