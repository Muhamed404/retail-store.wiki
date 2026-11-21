# The plan

**9 phases, 41 tasks, 15 weeks** — plus an optional **Phase 9 Hardening** (10 tasks, 3 weeks).
**One technology per phase.** Each phase builds on the one before and ends with something you can **show working**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roadmap-dark.svg">
  <img src="images/roadmap.svg" alt="Roadmap" width="100%">
</picture>

## Why this order
```
Infrastructure → Docker → Kubernetes → Jenkins → Helm & ArgoCD → Monitoring → Production → Load test
   machines       images     run them    automate   deploy by git    watch it     go live     prove it
```
Every phase needs only what the earlier ones produced: Docker needs servers, Kubernetes runs the images, Jenkins automates what we did by hand, GitOps replaces `kubectl apply`, monitoring watches the running system, production repeats it all with a gate.

## The phases at a glance
| Phase | Dates | Technology | Result at the end | Tasks |
|---|---|---|---|---|
| [[0 · Setup|Phase-0-Setup]] | 23 – 27 Nov | Git | Everyone has access and the same picture of the project. | 2 |
| [[1 · Infrastructure|Phase-1-Infrastructure]] | 30 Nov – 4 Dec | Linux · Ansible | Every server exists, is reachable, hardened and identical — built by Ansible, never by hand. | 2 |
| [[2 · Docker|Phase-2-Docker]] | 7 – 18 Dec | Docker · Compose · Harbor | The whole shop runs with one command, and our images live in our own registry. | 7 |
| [[3 · Kubernetes|Phase-3-Kubernetes]] | 21 Dec – 8 Jan | kubeadm · platform · YAML | The shop runs on Kubernetes with HTTPS and persistent data. | 6 |
| [[4 · Jenkins|Phase-4-Jenkins]] | 11 – 15 Jan | Jenkins · CI | A merge to `dev` builds, scans and deploys itself. | 4 |
| [[5 · Helm & ArgoCD|Phase-5-Helm-and-ArgoCD]] | 18 – 29 Jan | Helm · ArgoCD · GitOps | Staging deploys itself from git. Nobody runs `kubectl apply` any more. | 4 |
| [[6 · Monitoring|Phase-6-Monitoring]] | 1 – 12 Feb | Prometheus · Grafana · Loki | We can see traffic, errors, latency and logs — and get told when something breaks. | 6 |
| [[7 · Production|Phase-7-Production]] | 15 – 26 Feb | cluster-prod · the gate | Production exists, is backed up, and only changes through the Liveflow gate. | 5 |
| [[8 · Load test & demo|Phase-8-Load-test-and-demo]] | 1 – 5 Mar | k6 · Liveflow · demo | Prove the system holds under load, and tell the story end to end. | 5 |
| [[9 · Hardening (optional)|Phase-9-Hardening]] | 8 – 26 Mar | Security · SRE | A secure, resilient platform — proven by breaking it on purpose. | 10 |

## Working in a phase
All three of you work on the **same technology at the same time** — everyone learns every tool, in the same order. Inside a phase, tasks are split by who knows the tool best (the *Track* column on each page): **A** App & CI · **B** Infra · **C** GitOps & Monitoring. Owners: [[Team and Tasks|Team-and-Tasks]].

| When | What |
|---|---|
| Start of phase | 30 min: split the tasks, read the “done when” list together |
| Every day | short written update: done / doing / blocked |
| End of phase | show the “done when” list working, close the milestone |

Tasks: [Issues](https://github.com/Muhamed404/retail-store/issues) · [Milestones](https://github.com/Muhamed404/retail-store/milestones)

---

| [[← Home|Home]] | | [[Phase 0 →|Phase-0-Setup]] |
|:---|:---:|---:|
