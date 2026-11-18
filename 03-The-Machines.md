<sub>ACT 1 · UNDERSTAND &nbsp;·&nbsp; CHAPTER 3 OF 13 &nbsp; ●●●○○○○○○○○○○</sub>

# 3. The machines

> **In this chapter you will learn** which servers exist, what runs on each, their specs and network.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/machines-dark.svg">
  <img src="images/machines.svg" alt="Machines" width="100%">
</picture>

> Fill the **IP** and **Actual** columns when the VMs are created (issue #2). Never put passwords here.

## Machines
| Hostname | Role | vCPU | RAM | Disk | OS | IP | Actual (fill in) |
|---|---|---|---|---|---|---|---|
| `dev-01` | Dev server: Compose stack + Prometheus/cAdvisor | 4 | 8 GB | 60 GB | Ubuntu 24.04 | TBD | |
| `ci-01` | Jenkins + Harbor | 4 | 8 GB | 40 GB + **100 GB** data | Ubuntu 24.04 | TBD | |
| `stg-cp-01` | cluster-stg control plane | 2 | 4 GB | 40 GB | Ubuntu 24.04 | TBD | |
| `stg-wk-01` | cluster-stg worker (apps, DBs, monitoring) | 4 | 8 GB | 40 GB + **80 GB** Longhorn | Ubuntu 24.04 | TBD | |
| `prod-cp-01` | cluster-prod control plane | 2 | 4 GB | 40 GB | Ubuntu 24.04 | TBD | |
| `prod-wk-01` | cluster-prod worker | 4 | 8 GB | 40 GB + **80 GB** Longhorn | Ubuntu 24.04 | TBD | |
| *(optional)* `prod-wk-02` | 2nd prod worker – real HA + Longhorn replica 2 | 4 | 8 GB | 40 + 80 GB | Ubuntu 24.04 | TBD | |
| `liveflow-01` | Liveflow dashboard (can share ci-01) | 2 | 2 GB | 20 GB | Ubuntu 24.04 | TBD | |

**Total minimum:** ~20 vCPU, ~40 GB RAM, ~600 GB disk.
**Low on resources?** Use **k3s single-node** per cluster (`stg-01`, `prod-01`, 4 vCPU / 8 GB each) – write the decision in the table.

## Network
| Item | Value |
|---|---|
| Internal domain | `<domain>` (to decide) |
| MetalLB pool – stg | e.g. `x.x.x.240–245` (reserve with network owner) |
| MetalLB pool – prod | e.g. `x.x.x.246–250` |
| DNS | `*.stg.<domain>` → stg ingress IP, `*.prod.<domain>` / `shop.<domain>` → prod ingress IP, `harbor.<domain>`, `jenkins.<domain>` → ci-01 |

## Ports
| Host | Port | What |
|---|---|---|
| all | 22 | SSH (keys only) |
| dev-01 | 8888 | shop ui |
| dev-01 | 9090 | Prometheus (dev) |
| ci-01 | 443 | Harbor |
| ci-01 | 8080 / 443 | Jenkins |
| k8s cp | 6443 | Kubernetes API |
| k8s nodes | 80/443 via MetalLB IP | ingress |

## URLs (after setup)
| URL | What |
|---|---|
| `https://jenkins.<domain>` | Jenkins |
| `https://harbor.<domain>` | Harbor |
| `http://dev-01:8888` | Shop – dev |
| `https://shop.stg.<domain>` | Shop – staging |
| `https://shop.<domain>` | Shop – prod |
| `https://argocd.stg.<domain>` | ArgoCD |
| `https://grafana.{stg,prod}.<domain>` | Grafana |
| `https://longhorn.{stg,prod}.<domain>` | Longhorn UI (internal only) |

## How a machine is built
1. VM created with Ubuntu + our SSH keys.
2. Added to `ansible/inventory/hosts.ini`.
3. `ansible-playbook playbooks/common.yml --limit <host>`.
4. Role playbook (`harbor.yml`, `jenkins.yml`, `dev-server.yml`, `k8s-cluster.yml`).
No manual install on servers. If you had to, add it to Ansible.


> [!TIP]
> **Remember from this chapter**
> - ci-01 builds and stores images; dev-01 runs Compose.
> - Two separate clusters: staging and prod.
> - Every machine is built by Ansible, never by hand.

---

| [[← 2. The application|02-The-Application]] | [[Home]] | [[4. Tools and why →|04-Tools-and-Why]] |
|:---|:---:|---:|
