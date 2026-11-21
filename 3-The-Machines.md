<sub>PAGE 3 OF 7</sub>

# The machines

> [!NOTE]
> **In one line:** a few servers on our own network. We never set them up by hand — a tool called Ansible does it, so they are all the same.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/machines-dark.svg">
  <img src="images/machines.svg" alt="The machines" width="100%">
</picture>

| Machine | What it does |
|---|---|
| **esxi-01** | the physical server: every machine below is a VM on it |
| **dns-01** | turns names (`harbor.retail.internal`) into IP addresses for everyone |
| **vpn-01** | lets the team reach the lab from anywhere (Tailscale) |
| **ci-01** | builds and stores the packages (Jenkins + Harbor) |
| **dev-01** | runs the shop for developers |
| **cluster-stg** | runs the shop like production, for testing |
| **cluster-prod** | runs the shop for real users |
| **liveflow-01** | the dashboard where we watch everything |

A *cluster* is a group of servers managed by Kubernetes. It restarts apps that crash and adds copies when many people visit.

**More:** [[Sizes, IPs, ports|Details-Machines]] · [[All names and IPs|Constants]]

---

| [[← The shop|2-The-Shop]] | [[Home]] | [[The tools →|4-The-Tools]] |
|:---|:---:|---:|
