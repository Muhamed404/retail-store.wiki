<sub>PROJECT PLAN · PHASE 7 OF 9 · 15 – 26 Feb · CLUSTER-PROD · THE GATE</sub>

# Phase 7 · Production

> [!NOTE]
> **Goal:** Production exists, is backed up, and only changes through the Liveflow gate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p7-dark.svg">
  <img src="images/roadmap-p7.svg" alt="Phase 7 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| Everything works on staging. | ✅ **cluster-prod** with the same platform<br>✅ `values-prod.yaml` and an ArgoCD app with **manual** sync<br>✅ `Jenkinsfile.prod` with release and rollback<br>✅ Daily DB backups + Sealed Secrets key backup, restore tested<br>✅ Monitoring on prod |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#32](https://github.com/Muhamed404/retail-store/issues/32) | Install cluster-prod + platform | B · Infra | 2 days | #17–#21 |
| [#33](https://github.com/Muhamed404/retail-store/issues/33) | values-prod.yaml + ArgoCD app with MANUAL sync | C · GitOps & Mon. | 1 day | #26 #32 |
| [#35](https://github.com/Muhamed404/retail-store/issues/35) | Backups: databases + Sealed Secrets key | B · Infra | 1–2 days | #32 |
| [#34](https://github.com/Muhamed404/retail-store/issues/34) | Jenkinsfile.prod: release and rollback | A · App & CI | 1–2 days | #33 |
| [#36](https://github.com/Muhamed404/retail-store/issues/36) | Monitoring on prod | C · GitOps & Mon. | 1 day | #29 #30 #31 #32 |

Each issue has the full steps, files and check commands.

## In what order
#32 first (mostly re-running Phase 3 code). Then #33 and #35 in parallel. #34 after #33. #36 after #32.

## The phase is done when you can show this
- [ ] Jenkins `release` → ArgoCD OutOfSync → Liveflow gate → Sync → new version live, no downtime
- [ ] Jenkins `rollback` → previous version back
- [ ] A database restored from backup into staging

Show it to the whole team, then close the milestone.

## What you will learn
Reusing infrastructure code, manual promotion, disruption budgets, backup and restore.

---

| [[← Phase 6|Phase-6-Monitoring]] | [[The plan|The-Plan]] | [[Phase 8 →|Phase-8-Load-test-and-demo]] |
|:---|:---:|---:|
