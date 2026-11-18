<sub>ACT 2 · TOOLBOX &nbsp;·&nbsp; CHAPTER 4 OF 13 &nbsp; ●●●●○○○○○○○○○</sub>

# 4. Tools and why

> **In this chapter you will learn** every tool we use, why we chose it, and where its config lives.

| Tool | What it does | Why we chose it | Runs on | Config lives in |
|---|---|---|---|---|
| **Git + GitHub** | Code, PRs, issues, board | Free, PRs close issues automatically | cloud | both repos |
| **Docker** | Packages each service as an image | Same artifact from laptop to prod | everywhere | `src/*/Dockerfile` |
| **Docker Compose** | Runs the whole stack on one machine | Dev env in one command, no K8s needed | dev-01, laptops | `docker-compose.yml` |
| **Harbor** | Private image registry | On-prem, UI, robot accounts, retention, scanning | ci-01 | `ansible/playbooks/harbor.yml` |
| **Jenkins** | CI: build, test, scan, push, deploy dev, bump tags | Self-hosted, flexible, Liveflow reads it | ci-01 | `jenkins/Jenkinsfile.*` |
| **Trivy** | Scans images for CVEs | Free, fast, one command | inside Jenkins | `Jenkinsfile.dev`, `.trivyignore` |
| **Ansible** | Configures servers (users, Docker, Harbor, Jenkins, K8s) | Agentless (only SSH), readable YAML, repeatable | from our laptops | `ansible/` |
| **Kubernetes (kubeadm or k3s)** | Runs containers with self-healing and scaling | Industry standard; stg = prod | stg + prod clusters | `ansible/playbooks/k8s-cluster.yml` |
| **MetalLB** | Gives `LoadBalancer` services a real LAN IP | On-prem has no cloud load balancer | in each cluster | `platform/metallb/` |
| **ingress-nginx** | One entry point, routes by hostname | Standard, one IP for all web apps | in each cluster | `platform/ingress-nginx/` |
| **cert-manager** | Issues/renews TLS certificates | HTTPS automatically from our internal CA | in each cluster | `platform/cert-manager/` |
| **Longhorn** | Replicated disks for databases | On-prem storage using node disks, has backups | in each cluster | `platform/longhorn/` |
| **Sealed Secrets** | Encrypted secrets safe to commit | Public repos + GitOps need secrets in git, encrypted | in each cluster | `platform/sealed-secrets/` |
| **Helm** | Templates K8s YAML per environment | One chart, different values for stg/prod | laptops / ArgoCD | `helm/` |
| **ArgoCD** | Makes cluster = git | GitOps, drift repair, UI, manual gate for prod | cluster-stg (manages both) | `argocd/` |
| **Prometheus** | Collects metrics | Standard, ServiceMonitors, PromQL | each cluster + dev-01 | `monitoring/prometheus/` |
| **cAdvisor** | Container metrics without K8s | Dev runs Compose | dev-01 | `monitoring/compose/` |
| **Grafana** | Dashboards | Dashboards as JSON in git | each cluster | `monitoring/grafana/` |
| **Alertmanager** | Sends alerts | Comes with kube-prometheus-stack | each cluster | `monitoring/prometheus/rules/` |
| **Loki + Promtail** | Central logs | Cheap (indexes labels only), Grafana-native | each cluster | `monitoring/loki/` |
| **k6** | Load testing | Scripts in JS, runs in a container | from Jenkins | `k6/stress.js` |
| **Liveflow** | Delivery dashboard + prod gate | Our own tool, one screen for everything | separate server | separate repo |

## What we did NOT choose (and why)
| Alternative | Why not |
|---|---|
| GitHub Actions | Needs self-hosted runners anyway on-prem; Jenkins is what Liveflow integrates with. |
| Docker Hub / GHCR | Images must stay on-prem. |
| Plain `kubectl apply` from CI | No drift repair, no single source of truth. |
| Vault | Great but heavy for 3 people; Sealed Secrets is enough now. |
| Ceph / Rook | Too heavy for a small cluster; Longhorn is simpler. |
| ELK | Heavy on RAM; Loki is enough for us. |


> [!TIP]
> **Remember from this chapter**
> - Each tool has one clear job.
> - Config for every tool lives in git.
> - We chose simple, on-prem friendly tools over heavy ones.

---

| [[← 3. The machines|03-The-Machines]] | [[Home]] | [[5. Environments →|05-Environments]] |
|:---|:---:|---:|
