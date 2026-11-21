<sub>CHAPTER 11 OF 13 · RUN IT</sub>

# 11. Monitoring

> [!NOTE]
> **In short**
> - Metrics → Prometheus, logs → Loki.
> - Grafana and Liveflow read both.
> - Alerts reach a person through Alertmanager.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/monitoring-dark.svg">
  <img src="images/monitoring.svg" alt="Monitoring" width="100%">
</picture>

| What | dev | stg / prod |
|---|---|---|
| Metrics | Prometheus + cAdvisor + node-exporter (Compose) | kube-prometheus-stack |
| Dashboards | – (Liveflow) | Grafana, JSON in `monitoring/grafana/dashboards/` |
| Alerts | – | Alertmanager, rules in `monitoring/prometheus/rules/alerts.yaml` |
| Logs | Promtail → Loki optional | Loki + Promtail |

## Metrics endpoints
| Service | Path |
|---|---|
| ui, cart, orders (Java) | `/actuator/prometheus` (metric `http_server_requests_seconds_count`, label `status`) |
| catalog (Go) | `/metrics` |
| checkout (Node) | `/metrics` |

## Golden signals on every dashboard
Requests/s · Error rate (5xx) · p95 latency · CPU · Memory · Pods ready.

## Alerts
| Alert | Condition | Severity |
|---|---|---|
| PodCrashLooping | restarts increasing 10m | critical |
| High5xxRate | > 5% for 5m | critical |
| HighLatencyP95 | > 1s for 10m | warning |
| NodeDiskAlmostFull | < 15% free | warning |
| PVCAlmostFull | > 85% used | warning |

<details>
<summary><b>Logs query examples</b></summary>

```
{namespace="retail-store", app="orders"} |= "ERROR"
sum by (app) (rate({namespace="retail-store"} |= "Exception" [5m]))
```

</details>

---

| [[← 10. Secrets|10-Secrets]] | [[Home]] | [[12. When things break →|12-When-Things-Break]] |
|:---|:---:|---:|
