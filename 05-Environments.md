<sub>CHAPTER 5 OF 13 · TOOLBOX</sub>

# 5. Environments

> [!NOTE]
> **In short**
> - dev = Compose, fast and cheap.
> - staging = exactly like prod, auto-deployed.
> - prod = manual gate. The UI colour tells you where you are.

| | dev | staging | prod |
|---|---|---|---|
| Git branch | `dev` | `staging` | `main` (+ Jenkins prod job) |
| Runs on | dev-01, Docker Compose | cluster-stg, Kubernetes | cluster-prod, Kubernetes |
| Deployed by | Jenkins over SSH | ArgoCD **auto-sync** | ArgoCD **manual sync** (Liveflow gate) |
| Deploy config | `docker-compose.yml` + `.env` on server | `helm/environments/values-stg.yaml` | `helm/environments/values-prod.yaml` |
| Replicas | 1 | 1–2 | ≥2 + HPA (2–6) |
| UI theme (`RETAIL_UI_THEME`) | default | green | orange |
| Metrics | cAdvisor + Prometheus | kube-prometheus-stack | kube-prometheus-stack |
| Logs | `docker logs` / Promtail | Loki | Loki |
| Who can deploy | any merge to dev | any merge to staging | operator/admin in Liveflow |

The theme colour lets anyone see at a glance which environment they're looking at.



---

| [[← 4. Tools and why|04-Tools-and-Why]] | [[Home]] | [[6. Git workflow →|06-Git-Workflow]] |
|:---|:---:|---:|
