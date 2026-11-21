<sub>PROJECT PLAN · PHASE 4 OF 8 · 2 – 15 Jan</sub>

# Phase 4 · Helm & ArgoCD

> [!NOTE]
> **Goal:** Staging deploys itself from git. Nobody runs `kubectl apply` any more.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p4-dark.svg">
  <img src="images/roadmap-p4.svg" alt="Phase 4 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| The shop on staging, applied by hand from YAML. | ✅ A Helm chart per service + an umbrella chart<br>✅ `values-stg.yaml` — the only file that differs per environment<br>✅ ArgoCD with app-of-apps, auto-sync and self-heal on staging<br>✅ `Jenkinsfile.staging` that commits the new tag to the gitops repo |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#23](https://github.com/Muhamed404/retail-store/issues/23) | Helm charts for the 5 services + dynamodb-local | C · GitOps & Mon. | 3 days | #22 |
| [#24](https://github.com/Muhamed404/retail-store/issues/24) | values-stg.yaml and umbrella chart | C · GitOps & Mon. | 0.5 day | #23 |
| [#25](https://github.com/Muhamed404/retail-store/issues/25) | ArgoCD install + root app (app-of-apps) | C · GitOps & Mon. | 1–2 days | #23 #24 |
| [#26](https://github.com/Muhamed404/retail-store/issues/26) | Jenkinsfile.staging: build and bump tag in gitops repo | A · App & CI | 1–2 days | #14 #25 |

Each issue has the full steps, files and check commands.

## In what order
Mostly in order: #23 → #24 → #25. Track A writes #26 meanwhile and connects it when ArgoCD is up. **Phase 5 runs at the same time.**

## The phase is done when you can show this
- [ ] Merge `dev → staging` → bot commit in gitops → ArgoCD Synced → new version live
- [ ] `kubectl scale deploy ui --replicas=0` → ArgoCD restores it within minutes
- [ ] `helm lint` is clean for every chart

Show it to the whole team at the end of the phase, then close the milestone.

## What you will learn
Helm templating & values, GitOps, ArgoCD apps/projects, promotion through git.

---

| [[← Phase 3|Phase-3-Staging-cluster]] | [[The plan|The-Plan]] | [[Phase 5 →|Phase-5-Monitoring]] |
|:---|:---:|---:|
