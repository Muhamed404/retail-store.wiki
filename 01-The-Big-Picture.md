<sub>ACT 1 · UNDERSTAND &nbsp;·&nbsp; CHAPTER 1 OF 13 &nbsp; ●○○○○○○○○○○○○</sub>

# 1. The big picture

> **In this chapter you will learn** what this project is, the path a change takes, and why it is built this way.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/delivery-path-dark.svg">
  <img src="images/delivery-path.svg" alt="Delivery path" width="100%">
</picture>

## What is this project?
**retail-store** is a small online shop made of 5 services (from an AWS sample). The code isn't ours, but **everything that builds, ships, runs and watches it is ours** — 100% on our own servers.

Our job as a DevOps team is to make this true:
> A developer merges code, and within minutes it is running on dev, then staging, and — after a human approves — in production, with dashboards, alerts and a one-click rollback.

## The path, in plain words
| Step | What happens | Who/what does it |
|---|---|---|
| 1 · Code | A developer merges a pull request | GitHub |
| 2 · Build | The code becomes container images, they are scanned | Jenkins |
| 3 · Store | Images go to our registry; the version to run is written in git | Harbor · gitops repo |
| 4 · Deploy | The cluster is made to match git | ArgoCD |
| 5 · Run | The shop runs on dev, staging, prod | Compose · Kubernetes |
| Watch | One screen shows all of it, and opens the prod gate | Liveflow |

## Why two repos?
| Repo | Holds |
|---|---|
| [retail-store](https://github.com/Muhamed404/retail-store) | app code, Dockerfiles, Compose, Jenkinsfiles, k6 |
| [retail-store-gitops](https://github.com/Muhamed404/retail-store-gitops) | Ansible, platform, Helm, ArgoCD, monitoring |

Jenkins writes the new image tag into git. If it wrote into the app repo, that commit would start another build — forever. Separate repos also give us a clean **history of every deploy**.

<details>
<summary><b>Design decisions and what we rejected</b></summary>

| Decision | Why | Rejected |
|---|---|---|
| 100% on-prem | project requirement | AWS (DynamoDB, ECR) |
| Compose for dev | fast, one VM | a third cluster |
| Kubernetes for stg + prod | staging = prod | VMs with systemd |
| GitOps / ArgoCD | git is the truth, drift auto-fixed, revertable | `kubectl apply` from Jenkins |
| Manual prod sync | a human approves | auto-deploy to prod |
| Build once | tested = shipped | rebuild per env |
</details>


> [!TIP]
> **Remember from this chapter**
> - One image is built once and promoted dev → staging → prod.
> - dev and staging update by themselves; prod waits for a person.
> - Two repos: app code, and deploy state (gitops).

---

| [[← Home|Home]] | [[Home]] | [[2. The application →|02-The-Application]] |
|:---|:---:|---:|
