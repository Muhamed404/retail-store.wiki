<sub>ACT 3 · SHIP A CHANGE &nbsp;·&nbsp; CHAPTER 7 OF 13 &nbsp; ●●●●●●●○○○○○○</sub>

# 7. Build (CI)

> **In this chapter you will learn** what Jenkins does on each merge and how a red build protects us.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ci-pipeline-dark.svg">
  <img src="images/ci-pipeline.svg" alt="Pipeline" width="100%">
</picture>

All Jenkinsfiles are in `retail-store/jenkins/`.

| Job | File | Trigger | Parameters | Result |
|---|---|---|---|---|
| retail-store-dev | `Jenkinsfile.dev` | push to `dev` (webhook) | – | images in Harbor, running on dev-01 |
| retail-store-staging | `Jenkinsfile.staging` | push to `staging` | – | tag committed to `values-stg.yaml` → ArgoCD deploys |
| retail-store-prod | `Jenkinsfile.prod` | **manual only** | `VERSION`, `ACTION` = release / rollback | tag committed to `values-prod.yaml` → waits at gate |
| retail-store-k6 | `Jenkinsfile.k6` | manual / Liveflow | `TARGET_URL`, `VUS`, `DURATION` | load test report |

## Dev pipeline stages
1. **Checkout**
2. **Build** – `docker build` each service, tag = short git sha
3. **Scan** – Trivy, fail on CRITICAL
4. **Push** – Harbor `harbor.<domain>/retail-store/<svc>:<sha>`
5. **Deploy** – SSH to dev-01, `TAG=<sha> docker compose pull && up -d`
6. **Smoke test** – curl every health URL

## Staging pipeline
Build → Scan → Push → **Bump tag** (clone gitops repo, `yq -i '.<svc>.image.tag="<sha>"' values-stg.yaml`, commit, push) → optional wait for ArgoCD healthy.

## Prod pipeline
- `release`: verify images with `VERSION` exist in Harbor → write to `values-prod.yaml` → commit.
- `rollback`: write the previous tag (from gitops git history) → commit.
- Jenkins **does not sync** prod. The gate is in Liveflow.

## Jenkins credentials (IDs are fixed – Jenkinsfiles use them)
| ID | Type | Used for |
|---|---|---|
| `harbor-robot` | username/password | push images |
| `dev-ssh-key` | SSH private key | deploy to dev-01 |
| `github-bot` | token | commit tags to gitops repo |

## Image tags
- Always the **short git sha** (`a1b2c3d`). Never `latest` in stg/prod.
- The same image moves dev → stg → prod. We never rebuild for prod.


> [!TIP]
> **Remember from this chapter**
> - Six stages; any failure stops the rest.
> - Images are tagged with the git sha.
> - Credentials have fixed IDs used by every Jenkinsfile.

---

| [[← 6. Git workflow|06-Git-Workflow]] | [[Home]] | [[8. Deploy (GitOps) →|08-Deploy-GitOps]] |
|:---|:---:|---:|
