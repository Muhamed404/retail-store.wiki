<sub>DETAILS · you do not need this page to start</sub>

# Machines, specs, network

> [!NOTE]
> **In short**
> - ci-01 builds and stores images; dev-01 runs Compose.
> - Two separate clusters: staging and prod.
> - Every machine is built by Ansible, never by hand.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/machines-dark.svg">
  <img src="images/machines.svg" alt="Machines" width="100%">
</picture>

> IPs are the proposed plan from [[Constants]] (🟡 until confirmed in #52). Fill **Actual** when the VMs exist (issue #2). Never put passwords here.

## Machines
| Hostname | Role | vCPU | RAM | Disk | OS | IP | Actual (fill in) |
|---|---|---|---|---|---|---|---|
| `dev-01` | Dev server: Compose stack + Prometheus/cAdvisor | 4 | 8 GB | 60 GB | Ubuntu 24.04 | `192.168.64.10` 🟡 | |
| `ci-01` | Jenkins + Harbor | 4 | 8 GB | 40 GB + **100 GB** data | Ubuntu 24.04 | `192.168.64.11` 🟡 | |
| `stg-cp-01` | cluster-stg control plane | 2 | 4 GB | 40 GB | Ubuntu 24.04 | `192.168.64.20` 🟡 | |
| `stg-wk-01` | cluster-stg worker (apps, DBs, monitoring) | 4 | 8 GB | 40 GB + **80 GB** Longhorn | Ubuntu 24.04 | `192.168.64.21` 🟡 | |
| `prod-cp-01` | cluster-prod control plane | 2 | 4 GB | 40 GB | Ubuntu 24.04 | `192.168.64.30` 🟡 | |
| `prod-wk-01` | cluster-prod worker | 4 | 8 GB | 40 GB + **80 GB** Longhorn | Ubuntu 24.04 | `192.168.64.31` 🟡 | |
| *(optional)* `prod-wk-02` | 2nd prod worker – real HA + Longhorn replica 2 | 4 | 8 GB | 40 + 80 GB | Ubuntu 24.04 | `192.168.64.32` 🟡 | |
| `liveflow-01` | Liveflow dashboard (can share ci-01) | 2 | 2 GB | 20 GB | Ubuntu 24.04 | `192.168.64.40` 🟡 | |
| `dns-01` | DNS server (BIND9) for `retail.internal` | 1 | 1 GB | 10 GB | Ubuntu 24.04 | `192.168.64.53` 🟡 | |
| `vpn-01` | Tailscale subnet router: remote access for the team | 1 | 512 MB | 8 GB | Ubuntu 24.04 | `192.168.64.54` 🟡 | |

**Total minimum (all VMs):** ~22 vCPU, ~42 GB RAM, ~620 GB disk — this is what the ESXi host `esxi-01` (`192.168.64.5`) must hold, plus ~10% for ESXi itself.
**Low on resources?** Use **k3s single-node** per cluster (`stg-01`, `prod-01`, 4 vCPU / 8 GB each) – write the decision in the table.

## Network
Subnet, gateway, DNS, MetalLB ranges, pod / service CIDRs and every DNS name are on **[[Constants]]** (single source of truth). 🟡 = proposed, confirmed in Phase 0 (#52).

## How a machine is built
1. VM created with Ubuntu + our SSH keys.
2. Added to `ansible/inventory/hosts.ini`.
3. `ansible-playbook playbooks/common.yml --limit <host>`.
4. Role playbook (`harbor.yml`, `jenkins.yml`, `dev-server.yml`, `k8s-cluster.yml`).
No manual install on servers. If you had to, add it to Ansible.



