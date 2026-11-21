<sub>PROJECT PLAN · PHASE 0 OF 9 · 23 – 27 Nov</sub>

# Phase 0 · Setup

> [!NOTE]
> **Goal:** Everyone has access and the same picture of the project.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p0-dark.svg">
  <img src="images/roadmap-p0.svg" alt="Phase 0 in the roadmap" width="100%">
</picture>

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#1](https://github.com/Muhamed404/retail-store/issues/1) | Set up branches and PR rules | A · App & CI | 1–2 hours | — |
| [#3](https://github.com/Muhamed404/retail-store/issues/3) | Everyone runs the app locally once (onboarding) | Everyone | 2 hours each | — |
| [#52](https://github.com/Muhamed404/retail-store/issues/52) | Confirm the constants: domain, IPs, DNS, versions | B · Infra | 0.5 day | — |

Each issue has the full steps, files and check commands.

## In what order
All three run in parallel. **#52 first thing** — Phase 1 creates VMs with these IPs and names. Every value is on [[Constants]].

## The phase is done when you can show this
- [ ] A push straight to `main` is rejected
- [ ] Each person has commented what each service does
- [ ] [[Constants]] has no 🟡 left

Show it to the whole team, then close the milestone.

---

| [[← The plan|The-Plan]] | [[The plan|The-Plan]] | [[Phase 1 →|Phase-1-Infrastructure]] |
|:---|:---:|---:|
