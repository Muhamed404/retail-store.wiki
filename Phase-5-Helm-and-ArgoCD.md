<sub>PROJECT PLAN · PHASE 5 OF 9 · 18 – 29 Jan · HELM · ARGOCD · GITOPS</sub>

# Phase 5 · Helm & ArgoCD

> [!NOTE]
> **Goal:** Staging deploys itself from git. Nobody runs `kubectl apply` any more.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p5-dark.svg">
  <img src="images/roadmap-p5.svg" alt="Phase 5 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| Staging deployed by hand from YAML; Jenkins only knows dev. | ✅ A Helm chart per service + an umbrella chart<br>✅ `values-stg.yaml` — the only file that differs per environment<br>✅ ArgoCD with app-of-apps, auto-sync and self-heal<br>✅ `Jenkinsfile.staging` that commits the new tag to the gitops repo |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#23](https://github.com/Muhamed404/retail-store/issues/23) | Helm charts for the 5 services + dynamodb-local | C · GitOps & Mon. | 3 days | #22 |
| [#24](https://github.com/Muhamed404/retail-store/issues/24) | values-stg.yaml and umbrella chart | C · GitOps & Mon. | 0.5 day | #23 |
| [#25](https://github.com/Muhamed404/retail-store/issues/25) | ArgoCD install + root app (app-of-apps) | C · GitOps & Mon. | 1–2 days | #23 #24 |
| [#26](https://github.com/Muhamed404/retail-store/issues/26) | Jenkinsfile.staging: build and bump tag in gitops repo | A · App & CI | 1–2 days | #14 #25 |

Each issue has the full steps, files and check commands.

## In what order
In order: #23 → #24 → #25 → #26.

## The phase is done when you can show this
- [ ] Merge `dev → staging` → bot commit in gitops → ArgoCD Synced → new version live
- [ ] `kubectl scale deploy ui --replicas=0` → ArgoCD restores it within minutes
- [ ] `helm lint` is clean for every chart

Show it to the whole team, then close the milestone.

## What you will learn
Helm templating and values, GitOps, ArgoCD apps and projects, promotion through git.

---

| [[← Phase 4|Phase-4-Jenkins]] | [[The plan|The-Plan]] | [[Phase 6 →|Phase-6-Monitoring]] |
|:---|:---:|---:|
