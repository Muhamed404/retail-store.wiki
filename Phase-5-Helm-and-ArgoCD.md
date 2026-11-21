<sub>PROJECT PLAN · PHASE 5 OF 9 · 18 – 29 Jan · HELM · ARGOCD · GITOPS</sub>

# Phase 5 · Helm & ArgoCD

> [!NOTE]
> **Goal:** Staging deploys itself from git. Nobody runs `kubectl apply` any more.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p5-dark.svg">
  <img src="images/roadmap-p5.svg" alt="Phase 5 in the roadmap" width="100%">
</picture>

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

---

| [[← Phase 4|Phase-4-Jenkins]] | [[The plan|The-Plan]] | [[Phase 6 →|Phase-6-Monitoring]] |
|:---|:---:|---:|
