<sub>PROJECT PLAN · PHASE 6 OF 8 · 16 – 29 Jan</sub>

# Phase 6 · Production

> [!NOTE]
> **Goal:** Production exists, is backed up, and only changes through the Liveflow gate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p6-dark.svg">
  <img src="images/roadmap-p6.svg" alt="Phase 6 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| Everything working on staging. | ✅ **cluster-prod** with the same platform<br>✅ `values-prod.yaml` — more replicas, HPA, PodDisruptionBudgets — and **manual** sync<br>✅ `Jenkinsfile.prod` with release and rollback<br>✅ Daily DB backups + Sealed Secrets key backup, restore tested<br>✅ Monitoring on prod |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#32](https://github.com/Muhamed404/retail-store/issues/32) | Install cluster-prod + platform | B · Infra | 2 days | #17–#21 |
| [#33](https://github.com/Muhamed404/retail-store/issues/33) | values-prod.yaml + ArgoCD app with MANUAL sync | C · GitOps & Mon. | 1 day | #26 #32 |
| [#34](https://github.com/Muhamed404/retail-store/issues/34) | Jenkinsfile.prod: release and rollback | A · App & CI | 1–2 days | #33 |
| [#35](https://github.com/Muhamed404/retail-store/issues/35) | Backups: databases + Sealed Secrets key | B · Infra | 1–2 days | #32 |
| [#36](https://github.com/Muhamed404/retail-store/issues/36) | Monitoring on prod | C · GitOps & Mon. | 1 day | #29 #30 #31 #32 |

Each issue has the full steps, files and check commands.

## In what order
Track B: #32 first (mostly re-running Phase 3 code), then #35. Track C: #33 and #36 after #32. Track A: #34 after #33.

## The phase is done when you can show this
- [ ] Jenkins `release` → ArgoCD OutOfSync → Liveflow gate → Sync → new version live with no downtime
- [ ] Jenkins `rollback` → previous version back
- [ ] Restore a database from backup into staging

Show it to the whole team at the end of the phase, then close the milestone.

## What you will learn
Reusing infrastructure code, manual promotion, disruption budgets, backup & restore.

---

| [[← Phase 5|Phase-5-Monitoring]] | [[The plan|The-Plan]] | [[Phase 7 →|Phase-7-Load-test-and-demo]] |
|:---|:---:|---:|
