<sub>DETAILS · you do not need this page to start</sub>

# Jenkins pipelines

> [!NOTE]
> **In short**
> - Six stages; any failure stops the rest.
> - Images are tagged with the git sha.
> - Credentials have fixed IDs used by every Jenkinsfile.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ci-pipeline-dark.svg">
  <img src="images/ci-pipeline.svg" alt="Pipeline" width="100%">
</picture>

All Jenkinsfiles are in `retail-store/jenkins/`.

| Job | File | Trigger | Parameters | Result |
|---|---|---|---|---|
| retail-store-dev | `Jenkinsfile.dev` | push to `dev` (webhook) | – | images in Harbor, running on dev-01 |
| retail-store-staging | `Jenkinsfile.staging` | push to `staging` | – | tag committed to `values-stg.yaml` → ArgoCD deploys |
| retail-store-prod | `Jenkinsfile.prod` | **Liveflow only** (no webhook) | `VERSION` (`vX.Y.Z`), `ACTION` = release / rollback | staging image re-tagged as `vX.Y.Z`, committed to `values-prod.yaml` → waits at gate |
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
Started by Liveflow (Releases page), never by a webhook. Liveflow first creates the GitHub tag `vX.Y.Z`, then runs the job with `VERSION=vX.Y.Z`. Full steps: issue [#34](https://github.com/Muhamed404/retail-store/issues/34).

- `release` — **promote what passed staging, nothing is rebuilt:**
  1. read each service's sha from `values-stg.yaml`,
  2. re-tag the same image in Harbor: `crane tag harbor.<domain>/retail-store/<svc>:<sha> vX.Y.Z`,
  3. write `vX.Y.Z` into `values-prod.yaml` → commit `prod: release vX.Y.Z`.
- `rollback` — `VERSION` is an **older** `vX.Y.Z` that already exists: check it is in Harbor → write it into `values-prod.yaml` → commit. No build, no re-tag.
- The job sets `currentBuild.description = "image=…/ui:vX.Y.Z"` so Liveflow knows the version.
- Jenkins **does not sync** prod. The gate is in Liveflow.

<details>
<summary><b>Jenkins credentials</b></summary>

| ID | Type | Used for |
|---|---|---|
| `harbor-robot` | username/password | push images |
| `dev-ssh-key` | SSH private key | deploy to dev-01 |
| `github-bot` | token | commit tags to gitops repo |

</details>

## Image tags
| Where | Tag | Example |
|---|---|---|
| dev, staging | the **short git sha** | `a1b2c3d` |
| prod | a **version name** for the same image | `v1.2.0` (same digest as `a1b2c3d`) |

- The same image moves dev → stg → prod. We **never rebuild** for prod: `vX.Y.Z` is only a second name for the image that passed staging.
- Liveflow shows a release as **Live** when the running tag equals the GitHub tag — that is why prod uses `vX.Y.Z`.
- Never `latest` in stg/prod.



