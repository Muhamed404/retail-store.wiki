<sub>PROJECT PLAN · PHASE 4 OF 9 · 11 – 15 Jan · JENKINS · CI</sub>

# Phase 4 · Jenkins

> [!NOTE]
> **Goal:** A merge to `dev` builds, scans and deploys itself.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p4-dark.svg">
  <img src="images/roadmap-p4.svg" alt="Phase 4 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| Everything is built and deployed by hand. | ✅ Jenkins with plugins and the agreed credential IDs<br>✅ **dev-01** ready for deployment (`deploy` user, no sudo)<br>✅ `Jenkinsfile.dev`: build → scan → push → deploy → smoke test<br>✅ Trivy scanning stops builds with CRITICAL findings |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#12](https://github.com/Muhamed404/retail-store/issues/12) | Ansible role: Jenkins | B · Infra | 1 day | #10 |
| [#13](https://github.com/Muhamed404/retail-store/issues/13) | Ansible role: dev server | B · Infra | 0.5 day | #10 #11 #12 |
| [#14](https://github.com/Muhamed404/retail-store/issues/14) | Jenkinsfile.dev: build, push, deploy to dev | A · App & CI | 2–3 days | #9 #11 #12 #13 |
| [#16](https://github.com/Muhamed404/retail-store/issues/16) | Add image scanning (Trivy) to dev pipeline | A · App & CI | 0.5 day | #14 |

Each issue has the full steps, files and check commands.

## In what order
#12 → #13, then #14. The Jenkinsfile can be written while Jenkins is installed. #16 right after #14.

## The phase is done when you can show this
- [ ] Push an empty commit to `dev` → Jenkins goes green → the new git sha is running on dev-01
- [ ] An image with a CRITICAL CVE turns the build red; nothing is deployed
- [ ] No secret is printed in the console log

Show it to the whole team, then close the milestone.

## What you will learn
Jenkins pipelines, credentials, webhooks, SSH deploys, image scanning.

---

| [[← Phase 3|Phase-3-Kubernetes]] | [[The plan|The-Plan]] | [[Phase 5 →|Phase-5-Helm-and-ArgoCD]] |
|:---|:---:|---:|
