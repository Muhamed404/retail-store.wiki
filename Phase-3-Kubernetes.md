<sub>PROJECT PLAN · PHASE 3 OF 9 · 21 Dec – 8 Jan · KUBEADM · PLATFORM · YAML</sub>

# Phase 3 · Kubernetes

> [!NOTE]
> **Goal:** The shop runs on Kubernetes with HTTPS and persistent data.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p3-dark.svg">
  <img src="images/roadmap-p3.svg" alt="Phase 3 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| A shop that runs on Docker Compose. No cluster. | ✅ **cluster-stg**: control plane + worker, pulling from Harbor<br>✅ MetalLB, ingress-nginx, cert-manager, Longhorn, Sealed Secrets<br>✅ The shop deployed with plain YAML from `k8s/` at `https://shop.stg.<domain>` |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#17](https://github.com/Muhamed404/retail-store/issues/17) | Install Kubernetes: cluster-stg | B · Infra | 2–3 days | #10 #11 |
| [#18](https://github.com/Muhamed404/retail-store/issues/18) | Platform: MetalLB + ingress-nginx | B · Infra | 1 day | #17 |
| [#19](https://github.com/Muhamed404/retail-store/issues/19) | Platform: cert-manager with internal CA | B · Infra | 0.5–1 day | #18 |
| [#20](https://github.com/Muhamed404/retail-store/issues/20) | Platform: Longhorn storage | B · Infra | 0.5–1 day | #17 |
| [#21](https://github.com/Muhamed404/retail-store/issues/21) | Platform: Sealed Secrets | B · Infra | 0.5 day | #17 |
| [#22](https://github.com/Muhamed404/retail-store/issues/22) | Deploy retail-store on staging with plain YAML (k8s/) | C · GitOps & Mon. | 2–3 days | #18 #19 #20 #21 #11 |

Each issue has the full steps, files and check commands.

## In what order
#17 first. Then #18 → #19, while #20 and #21 run in parallel. #22 last — you can write the YAML early and test it on a local kind/minikube cluster. Jenkins does not exist yet, so push the 5 images to Harbor by hand.

## The phase is done when you can show this
- [ ] Open `https://shop.stg.<domain>` → trusted lock → full purchase
- [ ] `kubectl delete pod` on any service → it comes back
- [ ] Delete the MySQL pod → products are still there (Longhorn)

Show it to the whole team, then close the milestone.

## What you will learn
kubeadm/k3s, CNI, on-prem load balancing, ingress & TLS, storage, encrypted secrets, Deployments, probes, HPA.

---

| [[← Phase 2|Phase-2-Docker]] | [[The plan|The-Plan]] | [[Phase 4 →|Phase-4-Jenkins]] |
|:---|:---:|---:|
