<sub>PROJECT PLAN · PHASE 7 OF 8 · 30 Jan – 5 Feb</sub>

# Phase 7 · Load test & demo

> [!NOTE]
> **Goal:** Prove the system holds up under load, and tell the story end to end.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p7-dark.svg">
  <img src="images/roadmap-p7.svg" alt="Phase 7 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| A complete platform, never tested under pressure. | ✅ k6 load test runnable from Jenkins and Liveflow<br>✅ HPA and resources tuned from real numbers<br>✅ Liveflow connected to dev, staging and prod<br>✅ A runbook someone else can follow<br>✅ A rehearsed 15-minute demo |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#37](https://github.com/Muhamed404/retail-store/issues/37) | k6 stress test + Jenkinsfile.k6 | A · App & CI | 1–2 days | #22 #12 |
| [#38](https://github.com/Muhamed404/retail-store/issues/38) | Tune HPA and resources from load test | C · GitOps & Mon. | 1 day | #37 |
| [#39](https://github.com/Muhamed404/retail-store/issues/39) | Connect Liveflow to dev, staging, prod | A · App & CI | 1 day | #15 #26 #33 |
| [#40](https://github.com/Muhamed404/retail-store/issues/40) | Runbook + architecture docs | Everyone | 1–2 days | #34 #35 |
| [#41](https://github.com/Muhamed404/retail-store/issues/41) | Demo rehearsal | Everyone | 0.5 day | #38 #39 #40 |

Each issue has the full steps, files and check commands.

## In what order
#37 and #39 in parallel, then #38. #40 runs all week. #41 is last — everyone together.

## The phase is done when you can show this
- [ ] k6 at increasing load → HPA adds pods → no 5xx
- [ ] A teammate follows each runbook section alone
- [ ] Full demo twice: commit → dev → staging → gate → load test → rollback

Show it to the whole team at the end of the phase, then close the milestone.

## What you will learn
Load testing, autoscaling, operational docs, presenting technical work.

---

| [[← Phase 6|Phase-6-Production]] | [[The plan|The-Plan]] | [[Phase 8 (optional) →|Phase-8-Hardening]] |
|:---|:---:|---:|
