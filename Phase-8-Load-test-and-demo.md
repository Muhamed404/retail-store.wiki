<sub>PROJECT PLAN · PHASE 8 OF 9 · 1 – 5 Mar · K6 · LIVEFLOW · DEMO</sub>

# Phase 8 · Load test & demo

> [!NOTE]
> **Goal:** Prove the system holds under load, and tell the story end to end.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p8-dark.svg">
  <img src="images/roadmap-p8.svg" alt="Phase 8 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| A complete platform never tested under pressure. | ✅ k6 load test runnable from Jenkins and Liveflow<br>✅ HPA and resources tuned from real numbers<br>✅ Liveflow connected to dev, staging and prod<br>✅ A runbook someone else can follow<br>✅ A rehearsed 15-minute demo |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#37](https://github.com/Muhamed404/retail-store/issues/37) | k6 stress test + Jenkinsfile.k6 | A · App & CI | 1–2 days | #22 #12 |
| [#39](https://github.com/Muhamed404/retail-store/issues/39) | Connect Liveflow to dev, staging, prod | A · App & CI | 1 day | #15 #26 #33 |
| [#38](https://github.com/Muhamed404/retail-store/issues/38) | Tune HPA and resources from load test | C · GitOps & Mon. | 1 day | #37 |
| [#40](https://github.com/Muhamed404/retail-store/issues/40) | Runbook + architecture docs | Everyone | 1–2 days | #34 #35 |
| [#41](https://github.com/Muhamed404/retail-store/issues/41) | Demo rehearsal | Everyone | 0.5 day | #38 #39 #40 |

Each issue has the full steps, files and check commands.

## In what order
#37 and #39 in parallel, then #38. #40 runs all week. #41 is last — everyone together.

## The phase is done when you can show this
- [ ] k6 at increasing load → HPA adds pods → no 5xx
- [ ] A teammate follows each runbook section alone
- [ ] Full demo twice: commit → dev → staging → gate → load test → rollback

Show it to the whole team, then close the milestone.

## What you will learn
Load testing, autoscaling, operational docs, presenting technical work.

---

| [[← Phase 7|Phase-7-Production]] | [[The plan|The-Plan]] | [[Phase 9 (optional) →|Phase-9-Hardening]] |
|:---|:---:|---:|
