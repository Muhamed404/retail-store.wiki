<sub>PAGE 6 OF 7</sub>

# Staying healthy

> [!NOTE]
> **In one line:** we watch the shop with charts, alerts and logs. If a release is bad, we go back to the old version.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/monitoring-dark.svg">
  <img src="images/monitoring.svg" alt="Monitoring" width="100%">
</picture>

| We want to know… | We look at… |
|---|---|
| Is it fast? Any errors? | **Grafana** charts |
| Did something just break? | an **alert** arrives in chat |
| What did the app say? | **logs** (in Grafana or Liveflow) |

## Passwords (secrets)
Our repos are **public**. A password in git is a leaked password. We write secrets in an **encrypted** form that only the cluster can open (*Sealed Secrets*).

## When a release is bad
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/when-things-break-dark.svg">
  <img src="images/when-things-break.svg" alt="What to do" width="100%">
</picture>

Simplest case: in Liveflow press **Roll back**, then press the prod button. The old version is back.

**More:** [[Monitoring details|Details-Monitoring]] · [[Secrets details|Details-Secrets]] · [[Step-by-step fixes|Details-Runbook]]

---

| [[← A change’s trip|5-The-Trip-of-a-Change]] | [[Home]] | [[Your first task →|7-Your-First-Task]] |
|:---|:---:|---:|
