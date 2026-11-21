<sub>PROJECT PLAN · PHASE 2 OF 7 · 30 Nov – 18 Dec</sub>

# Phase 2 · Servers & CI

> [!NOTE]
> **Goal:** A merge to `dev` builds, scans and deploys itself — no human steps.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p2-dark.svg">
  <img src="images/roadmap-p2.svg" alt="Phase 2 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| Images that build on a laptop. Empty servers. | ✅ Every server configured by Ansible (users, SSH, firewall, Docker)<br>✅ **Harbor** — our private image registry<br>✅ **Jenkins** with the agreed credentials<br>✅ **dev-01** running the shop with Compose<br>✅ `Jenkinsfile.dev`: build → scan → push → deploy → smoke test<br>✅ Prometheus + cAdvisor watching dev |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#10](https://github.com/Muhamed404/retail-store/issues/10) | Ansible role: common (base hardening) | B · Infra | 1–2 days | #2 |
| [#11](https://github.com/Muhamed404/retail-store/issues/11) | Ansible role: Harbor registry | B · Infra | 1–2 days | #10 |
| [#12](https://github.com/Muhamed404/retail-store/issues/12) | Ansible role: Jenkins | B · Infra | 1 day | #10 |
| [#13](https://github.com/Muhamed404/retail-store/issues/13) | Ansible role: dev server | B · Infra | 0.5 day | #10 #11 |
| [#14](https://github.com/Muhamed404/retail-store/issues/14) | Jenkinsfile.dev: build, push, deploy to dev | A · App & CI | 2–3 days | #9 #11 #12 #13 |
| [#16](https://github.com/Muhamed404/retail-store/issues/16) | Add image scanning (Trivy) to dev pipeline | A · App & CI | 0.5 day | #14 |
| [#15](https://github.com/Muhamed404/retail-store/issues/15) | Dev monitoring: cAdvisor + Prometheus on dev server | C · GitOps & Mon. | 1 day | #14 |

Each issue has the full steps, files and check commands.

## In what order
Track B goes first: #10 → #11 + #12 in parallel → #13. Track A writes `Jenkinsfile.dev` (#14) while B builds the servers, then connects it. #16 and #15 come right after #14.

## The phase is done when you can show this
- [ ] Push an empty commit to `dev` → Jenkins goes green → new git sha running on dev-01
- [ ] Add an image with a CRITICAL CVE → build goes red, nothing deployed
- [ ] Run every playbook twice → second run `changed=0`

Show it to the whole team at the end of the phase, then close the milestone.

## What you will learn
Ansible roles & idempotency, private registries & TLS, Jenkins pipelines & credentials, image scanning.

---

| [[← Phase 1|Phase-1-Containers]] | [[The plan|The-Plan]] | [[Phase 3 →|Phase-3-Staging-cluster]] |
|:---|:---:|---:|
