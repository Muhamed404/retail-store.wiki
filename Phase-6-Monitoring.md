<sub>PROJECT PLAN · PHASE 6 OF 9 · 1 – 12 Feb · PROMETHEUS · GRAFANA · LOKI</sub>

# Phase 6 · Monitoring

> [!NOTE]
> **Goal:** We can see traffic, errors, latency and logs — and get told when something breaks.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-p6-dark.svg">
  <img src="images/roadmap-p6.svg" alt="Phase 6 in the roadmap" width="100%">
</picture>

## Before → after
| Before this phase | After this phase |
|---|---|
| Working dev and staging, but no visibility. | ✅ Prometheus + cAdvisor watching dev-01<br>✅ kube-prometheus-stack on staging via ArgoCD<br>✅ ServiceMonitors for all 5 services<br>✅ Dashboards stored in git and 5 alert rules<br>✅ Loki + Promtail for logs |

## The tasks
| Issue | Task | Track | Estimate | Needs first |
|---|---|---|---|---|
| [#15](https://github.com/Muhamed404/retail-store/issues/15) | Dev monitoring: cAdvisor + Prometheus on dev server | C · GitOps & Mon. | 1 day | #14 |
| [#27](https://github.com/Muhamed404/retail-store/issues/27) | kube-prometheus-stack on staging | C · GitOps & Mon. | 1 day | #20 #25 |
| [#28](https://github.com/Muhamed404/retail-store/issues/28) | ServiceMonitors for all services | C · GitOps & Mon. | 0.5–1 day | #27 |
| [#31](https://github.com/Muhamed404/retail-store/issues/31) | Loki + Promtail | C · GitOps & Mon. | 1 day | #27 |
| [#29](https://github.com/Muhamed404/retail-store/issues/29) | Grafana dashboards (golden signals per service) | C · GitOps & Mon. | 1–2 days | #28 |
| [#30](https://github.com/Muhamed404/retail-store/issues/30) | Alert rules | C · GitOps & Mon. | 1 day | #28 |

Each issue has the full steps, files and check commands.

## In what order
#15 is independent (dev). On staging: #27 first, then #28 and #31 in parallel, then #29 and #30.

## The phase is done when you can show this
- [ ] Generate traffic → dashboards show requests, errors and latency per service
- [ ] Scale catalog to 0 → `High5xxRate` fires in chat → resolves after scaling back
- [ ] `{app="orders"} |= "ERROR"` in Grafana returns log lines

Show it to the whole team, then close the milestone.

## What you will learn
Prometheus and PromQL, ServiceMonitors, dashboards as code, alert design, central logging.

---

| [[← Phase 5|Phase-5-Helm-and-ArgoCD]] | [[The plan|The-Plan]] | [[Phase 7 →|Phase-7-Production]] |
|:---|:---:|---:|
