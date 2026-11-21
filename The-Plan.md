# The plan

**8 phases, 41 tasks, 11 weeks** — plus an optional **Phase 8 (10 tasks, 3 weeks)** — from empty servers to a production platform with a live demo.
Each phase ends with something you can **show working**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-dark.svg">
  <img src="images/roadmap.svg" alt="Roadmap" width="100%">
</picture>

## The phases at a glance
| Phase | Dates | Result at the end | Tasks |
|---|---|---|---|
| [[0 · Setup|Phase-0-Setup]] | 23 – 27 Nov | Everyone has access and the same picture of the project. | 3 |
| [[1 · Containers|Phase-1-Containers]] | 24 Nov – 4 Dec | The whole shop runs with one command on any laptop. | 6 |
| [[2 · Servers & CI|Phase-2-Servers-and-CI]] | 30 Nov – 18 Dec | A merge to `dev` builds, scans and deploys itself — no human steps. | 7 |
| [[3 · Staging cluster|Phase-3-Staging-cluster]] | 14 Dec – 1 Jan | The shop runs on Kubernetes, with HTTPS and persistent data. | 6 |
| [[4 · Helm & ArgoCD|Phase-4-Helm-and-ArgoCD]] | 2 – 15 Jan | Staging deploys itself from git. Nobody runs `kubectl apply` any more. | 4 |
| [[5 · Monitoring|Phase-5-Monitoring]] | 2 – 15 Jan | We can see traffic, errors, latency and logs — and get told when something breaks. | 5 |
| [[6 · Production|Phase-6-Production]] | 16 – 29 Jan | Production exists, is backed up, and only changes through the Liveflow gate. | 5 |
| [[7 · Load test & demo|Phase-7-Load-test-and-demo]] | 30 Jan – 5 Feb | Prove the system holds up under load, and tell the story end to end. | 5 |
| [[8 · Hardening (optional)|Phase-8-Hardening]] | 6 – 26 Feb | A secure, resilient platform — proven by breaking it on purpose. | 10 |

## The three tracks
| Track | Does | Busiest in |
|---|---|---|
| **A · App & CI** | Dockerfiles, Compose, Jenkins, Trivy, k6, Liveflow | Phases 1, 2, 7 |
| **B · Infra** | VMs, Ansible, Harbor, Jenkins install, Kubernetes, platform, backups | Phases 2, 3, 6 |
| **C · GitOps & Monitoring** | Kubernetes YAML, Helm, ArgoCD, Prometheus, Grafana, Loki | Phases 3, 4, 5 |

Owners are in [[Team and Tasks|Team-and-Tasks]]. All tasks: [Issues](https://github.com/Muhamed404/retail-store/issues) · [Milestones](https://github.com/Muhamed404/retail-store/milestones)

## How each week works
| When | What |
|---|---|
| Start of week | 30 min: pick the week’s issues |
| Every day | short written update: done / doing / blocked |
| End of phase | show the “done when” list working, close the milestone |

---

| [[← Home|Home]] | | [[Phase 0 →|Phase-0-Setup]] |
|:---|:---:|---:|
