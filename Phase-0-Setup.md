<sub>PROJECT PLAN · PHASE 0 OF 7 · 23 – 27 Nov</sub>

# Phase 0 · Setup

> [!NOTE]
> **Goal:** Everyone has access and the same picture of the project.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p0-dark.svg">
  <img src="images/roadmap-p0.svg" alt="Phase 0 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| Nothing yet — just two empty-ish repos and some VMs. | ✅ `dev`, `staging`, `main` branches with protection rules<br>✅ A table of every VM (IP, CPU, RAM, disk) in [[3. The machines|03-The-Machines]]<br>✅ All 3 people can SSH into every VM; `ansible all -m ping` is green<br>✅ Everyone has run the shop locally and knows the 5 services |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#1](https://github.com/Muhamed404/retail-store/issues/1) | Set up branches and PR rules | A · App & CI | 1–2 hours | — |
| [#2](https://github.com/Muhamed404/retail-store/issues/2) | Inventory servers/VMs and access | B · Infra | 0.5 day | — |
| [#3](https://github.com/Muhamed404/retail-store/issues/3) | Everyone runs the app locally once (onboarding) | Everyone | 2 hours each | — |

Each issue has the full steps, files and check commands.

## In what order
All three tasks run in parallel. #2 is the one that can block later phases — start the VM requests on day one.

## The phase is done when you can show this
- [ ] Each person SSHs into a VM of the others’ choosing
- [ ] `ansible all -m ping` → all green
- [ ] A push straight to `main` is rejected

Show it to the whole team at the end of the phase, then close the milestone.

## What you will learn
Read chapters 1–3 of this wiki.

---

| [[← The plan|The-Plan]] | [[The plan|The-Plan]] | [[Phase 1 →|Phase-1-Containers]] |
|:---|:---:|---:|
