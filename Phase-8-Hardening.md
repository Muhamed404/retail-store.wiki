<sub>PROJECT PLAN · PHASE 8 OF 8 · 6 – 26 Feb · OPTIONAL</sub>

# Phase 8 · Hardening (optional)

> [!NOTE]
> **Goal:** Turn a working platform into a secure, resilient one — and prove it by breaking it on purpose.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p8-dark.svg">
  <img src="images/roadmap-p8.svg" alt="Phase 8 in the roadmap" width="100%">
</picture>

> [!IMPORTANT]
> Start this phase **only after Phase 7 is done**. Pick the tasks that teach the most — you don't have to do all ten.

## Before → after
| Before this phase | After this phase |
|---|---|
| A full platform that works.<br>Admin access for everyone, any pod can talk to any pod, one control plane, untested recovery. | ✅ VMs created by Terraform<br>✅ Staging rebuilt from zero, recovery time measured<br>✅ Least-privilege access (RBAC)<br>✅ Only allowed traffic between services<br>✅ Restricted pods, signed images only<br>✅ 3 control planes in prod<br>✅ SLOs with burn-rate alerts<br>✅ Postmortems from game days<br>✅ Canary releases with automatic rollback |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#42](https://github.com/Muhamed404/retail-store/issues/42) | Terraform: create the VMs as code | B · Infra | 2–3 days | #32 |
| [#43](https://github.com/Muhamed404/retail-store/issues/43) | Disaster-recovery drill: rebuild staging from zero | B · Infra | 1 day + fixes | #35 #40 |
| [#44](https://github.com/Muhamed404/retail-store/issues/44) | Kubernetes RBAC: least-privilege access | C · GitOps & Mon. | 1 day | #25 |
| [#45](https://github.com/Muhamed404/retail-store/issues/45) | NetworkPolicies: only allowed traffic between services | C · GitOps & Mon. | 1–2 days | #23 |
| [#46](https://github.com/Muhamed404/retail-store/issues/46) | Pod Security Standards: restricted namespace | C · GitOps & Mon. | 1 day | #23 |
| [#47](https://github.com/Muhamed404/retail-store/issues/47) | Sign images with Cosign and verify before deploy | A · App & CI | 1–2 days | #26 |
| [#48](https://github.com/Muhamed404/retail-store/issues/48) | High availability: 3 control-plane nodes in prod | B · Infra | 2 days | #32 |
| [#49](https://github.com/Muhamed404/retail-store/issues/49) | SLOs and alerts based on them | C · GitOps & Mon. | 1–2 days | #29 #30 |
| [#50](https://github.com/Muhamed404/retail-store/issues/50) | Game day: incident simulation + postmortem | Everyone | 0.5 day each | #30 #40 |
| [#51](https://github.com/Muhamed404/retail-store/issues/51) | Canary releases with Argo Rollouts | C · GitOps & Mon. | 2 days | #33 #29 |

## In what order
Four small groups — each can run on its own:

| Group | Tasks | Why together |
|---|---|---|
| 🛡️ **Security** | #44 RBAC → #46 Pod Security → #45 NetworkPolicies → #47 Cosign | from "who can access" to "what can run" to "what can talk" |
| 🏗️ **Resilience** | #42 Terraform → #48 HA control planes → #43 DR drill | build machines as code, then survive losing them |
| 📏 **SRE** | #49 SLOs → #50 Game day | define "OK" first, then test it |
| 🚦 **Releases** | #51 Canary | uses the SLO metrics from #49 |

**Recommended if time is short:** #43 DR drill · #44 RBAC · #45 NetworkPolicies · #50 Game day — the four with the biggest learning and interview value.

## The phase is done when you can show this
- [ ] Staging destroyed and back from git + backups, with the time written down
- [ ] Liveflow's token can read but cannot delete anything
- [ ] `cart` cannot reach the catalog database
- [ ] An unsigned or privileged pod is rejected
- [ ] One prod control plane powered off → shop keeps working
- [ ] A bad canary version is rolled back by itself
- [ ] At least one postmortem written, with its follow-up issues

## What you will learn
Infrastructure as code for VMs, disaster recovery, Kubernetes security (RBAC, NetworkPolicies, Pod Security, supply-chain signing), etcd & HA, SLOs and error budgets, incident response, progressive delivery.

---

| [[← Phase 7|Phase-7-Load-test-and-demo]] | [[The plan|The-Plan]] | [[Back to the plan →|The-Plan]] |
|:---|:---:|---:|
