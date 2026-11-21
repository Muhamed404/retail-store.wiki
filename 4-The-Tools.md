<sub>PAGE 4 OF 7</sub>

# The tools

> [!NOTE]
> **In one line:** each tool has one job. We learn them one at a time, in the order of the plan.

| Tool | One-line job | Phase |
|---|---|---|
| **Ansible** | sets up servers the same way every time | 1 |
| **Docker** | puts an app in a box that runs anywhere | 2 |
| **Docker Compose** | starts the whole shop with one command | 2 |
| **Harbor** | our private store for the boxes (images) | 2 |
| **Kubernetes** | runs the boxes on many servers and keeps them alive | 3 |
| **Jenkins** | does the build and checks by itself | 4 |
| **Trivy** | checks a box for known security problems | 4 |
| **Helm** | one template for the shop, different settings per place | 5 |
| **ArgoCD** | makes the cluster match what is written in git | 5 |
| **Prometheus** | collects numbers (visitors, errors) | 6 |
| **Grafana** | draws those numbers as charts | 6 |
| **Loki** | collects the apps’ messages (logs) | 6 |
| **k6** | sends fake visitors to test the load | 8 |
| **Liveflow** | one screen for everything, and the prod button | 8 |

**More:** [[Why each tool|Details-Tools]] · [[Words you may not know|Glossary]]

---

| [[← The machines|3-The-Machines]] | [[Home]] | [[A change’s trip →|5-The-Trip-of-a-Change]] |
|:---|:---:|---:|
