<sub>PROJECT PLAN · PHASE 5 OF 8 · 2 – 15 Jan</sub>

# Phase 5 · Monitoring

> [!NOTE]
> **Goal:** We can see traffic, errors, latency and logs — and get told when something breaks.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p5-dark.svg">
  <img src="images/roadmap-p5.svg" alt="Phase 5 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| A working staging cluster, but no visibility. | ✅ kube-prometheus-stack (Prometheus, Grafana, Alertmanager) via ArgoCD<br>✅ ServiceMonitors for all 5 services<br>✅ Grafana dashboards stored in git<br>✅ 5 alert rules that reach the team<br>✅ Loki + Promtail for logs |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#27](https://github.com/Muhamed404/retail-store/issues/27) | kube-prometheus-stack on staging | C · GitOps & Mon. | 1 day | #20 #25 |
| [#28](https://github.com/Muhamed404/retail-store/issues/28) | ServiceMonitors for all services | C · GitOps & Mon. | 0.5–1 day | #27 |
| [#31](https://github.com/Muhamed404/retail-store/issues/31) | Loki + Promtail | C · GitOps & Mon. | 1 day | #27 |
| [#29](https://github.com/Muhamed404/retail-store/issues/29) | Grafana dashboards (golden signals per service) | C · GitOps & Mon. | 1–2 days | #28 |
| [#30](https://github.com/Muhamed404/retail-store/issues/30) | Alert rules | C · GitOps & Mon. | 1 day | #28 |

Each issue has the full steps, files and check commands.

## In what order
#27 first. Then #28 and #31 in parallel. #29 and #30 need #28.

## The phase is done when you can show this
- [ ] Generate traffic → dashboard shows requests, errors and latency per service
- [ ] Scale catalog to 0 → `High5xxRate` alert reaches chat → resolves after scaling back
- [ ] Search `{app="orders"} |= "ERROR"` in Grafana → log lines appear

Show it to the whole team at the end of the phase, then close the milestone.

## What you will learn
Prometheus & PromQL, ServiceMonitors, dashboards as code, alert design, central logging.

---

| [[← Phase 4|Phase-4-Helm-and-ArgoCD]] | [[The plan|The-Plan]] | [[Phase 6 →|Phase-6-Production]] |
|:---|:---:|---:|
