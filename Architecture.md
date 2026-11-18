# Architecture

> **In one sentence:** a developer merges code → Jenkins builds an image → the image goes to **dev** automatically, to **staging** automatically through git, and to **prod** only after a person opens the gate in Liveflow.

**On this page**
1. [The big picture](#1-the-big-picture)
2. [Where everything runs](#2-where-everything-runs)
3. [Automation flows](#3-automation-flows) – dev · staging · prod · rollback
4. [Inside a cluster](#4-inside-a-cluster)
5. [How traffic reaches the shop](#5-how-traffic-reaches-the-shop)
6. [Monitoring flow](#6-monitoring-flow)
7. [Secrets flow](#7-secrets-flow)
8. [How a server is built](#8-how-a-server-is-built-automation)
9. [Design decisions](#9-design-decisions)

---

## 1. The big picture

```mermaid
flowchart LR
    dev([👩‍💻 Developer]) -->|PR / merge| app[(retail-store<br/>repo)]
    app -->|webhook| jenkins[⚙️ Jenkins]
    jenkins -->|push image| harbor[(🐳 Harbor)]
    jenkins -->|SSH + compose| devsrv[🖥️ dev-01<br/>Docker Compose]
    jenkins -->|commit image tag| gitops[(retail-store-gitops<br/>repo)]
    gitops -->|watched by| argo[🔄 ArgoCD]
    argo -->|auto sync| stg[☸️ cluster-stg]
    argo -.->|manual sync<br/>🔒 gate| prod[☸️ cluster-prod]
    harbor -.->|pull| devsrv & stg & prod
    lf[📊 Liveflow] -.->|reads| jenkins & argo & stg & prod
    lf -->|opens gate| argo

    classDef repo fill:#1f6feb,color:#fff,stroke:none
    classDef env fill:#16a34a,color:#fff,stroke:none
    classDef gate fill:#dc2626,color:#fff,stroke:none
    class app,gitops,harbor repo
    class devsrv,stg env
    class prod gate
```

| Colour | Meaning |
|---|---|
| 🔵 blue | where things are **stored** (git repos, image registry) |
| 🟢 green | environments that update **automatically** |
| 🔴 red | prod – updates **only by a human** |

---

## 2. Where everything runs

```mermaid
flowchart TB
    subgraph LAN["🏢 On-prem network"]
        direction TB
        subgraph CI["ci-01"]
            J[Jenkins]
            H[Harbor]
        end
        subgraph DEV["dev-01"]
            C[Compose: 5 services + 5 DBs]
            P1[Prometheus + cAdvisor]
        end
        subgraph STG["cluster-stg"]
            S1[stg-cp-01<br/>control plane]
            S2[stg-wk-01<br/>worker]
        end
        subgraph PROD["cluster-prod"]
            R1[prod-cp-01<br/>control plane]
            R2[prod-wk-01<br/>worker]
        end
        LF[liveflow-01<br/>Liveflow]
    end
    GH[(☁️ GitHub)] <--> J
    GH --> STG
```

Specs, IPs and ports → [[Infrastructure]].

---

## 3. Automation flows

### 3.1 Merge to `dev` → dev server (fully automatic, ~10 min)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant GH as GitHub (retail-store)
    participant J as Jenkins
    participant T as Trivy
    participant H as Harbor
    participant D as dev-01

    Dev->>GH: merge PR into dev
    GH->>J: webhook
    J->>J: docker build ×5 (tag = git sha)
    J->>T: scan images
    alt CRITICAL vulnerability
        T-->>J: fail ❌
        J-->>Dev: build red, nothing deployed
    else clean
        T-->>J: ok ✅
        J->>H: push images
        J->>D: SSH: docker compose pull && up -d
        J->>D: curl health URLs
        D-->>J: 200 OK
        J-->>Dev: build green 🎉
    end
```

### 3.2 Merge to `staging` → cluster-stg (automatic through git)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant J as Jenkins
    participant H as Harbor
    participant G as GitHub (gitops)
    participant A as ArgoCD
    participant K as cluster-stg

    Dev->>J: merge dev → staging
    J->>H: build + scan + push images
    J->>G: commit "stg: ui → a1b2c3d"<br/>(values-stg.yaml)
    A->>G: polls / webhook – sees new commit
    A->>K: auto sync (rolling update)
    K-->>A: Healthy ✅
    Note over A,K: If someone edits the cluster by hand,<br/>ArgoCD (self-heal) puts git's version back
```

**Why Jenkins writes to git instead of `kubectl apply`:** git becomes the history of every deploy. Rollback = revert a commit.

### 3.3 Release to prod (a human decides)

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator
    participant J as Jenkins (prod job)
    participant G as GitHub (gitops)
    participant A as ArgoCD
    participant L as Liveflow
    participant K as cluster-prod

    Op->>J: Build with ACTION=release, VERSION=a1b2c3d
    J->>J: check image exists in Harbor
    J->>G: commit "prod: release a1b2c3d"
    A->>G: sees commit
    A-->>L: retail-store-prod is OutOfSync
    L-->>Op: 🔒 Gate: "a0f9e8d → a1b2c3d"
    Op->>L: types "prod" + Sync
    L->>A: sync
    A->>K: rolling update (no downtime)
    K-->>L: pods ready, metrics OK ✅
```

### 3.4 Rollback

```mermaid
flowchart LR
    bad([😱 Errors after release]) --> choose{How?}
    choose -->|fastest| lf[Liveflow → Releases → Roll back]
    choose -->|via Jenkins| jr[prod job<br/>ACTION=rollback]
    jr --> commit[commit previous tag<br/>to values-prod.yaml]
    commit --> gate[🔒 Liveflow gate → Sync]
    lf --> gate
    gate --> ok([✅ previous version live])
```

### 3.5 The same image travels everywhere

```mermaid
flowchart LR
    b[🔨 built once<br/>tag a1b2c3d] --> d[dev] --> s[staging] --> p[prod]
    style b fill:#f59e0b,color:#000
```
We **never rebuild for prod** – what was tested is exactly what ships.

---

## 4. Inside a cluster

```mermaid
flowchart TB
    ing[ingress-nginx<br/>shop.&lt;env&gt;.&lt;domain&gt;] --> ui
    subgraph ns["namespace: retail-store"]
        ui[ui<br/>Java]
        ui --> catalog[catalog<br/>Go] & cart[cart<br/>Java] & orders[orders<br/>Java] & checkout[checkout<br/>NestJS]
        checkout --> orders
        catalog --> mysql[(MySQL)]
        cart --> ddb[(DynamoDB Local)]
        orders --> pg[(Postgres)]
        orders --> mq[[RabbitMQ]]
        checkout --> redis[(Redis)]
    end
    mysql & ddb & pg & mq & redis -.-> lh[(💾 Longhorn volumes)]
```

Every app pod has: health probes · CPU/memory limits · non-root user · HPA (CPU 70%).

---

## 5. How traffic reaches the shop

```mermaid
flowchart LR
    user([🧑 Browser]) -->|https://shop.stg.domain| dns[DNS]
    dns -->|LAN IP| mlb[MetalLB<br/>gives the IP]
    mlb --> ing[ingress-nginx<br/>picks service by hostname]
    cm[cert-manager] -.->|TLS certificate| ing
    ing --> svc[Service: ui] --> pods[ui pods]
```

| Component | Job in one line |
|---|---|
| MetalLB | "There's no cloud load balancer – I'll hand out real LAN IPs." |
| ingress-nginx | "One IP, I route by hostname: shop, grafana, argocd…" |
| cert-manager | "I create and renew HTTPS certificates automatically." |

---

## 6. Monitoring flow

```mermaid
flowchart LR
    subgraph apps[Services]
        a1[ui / cart / orders<br/>/actuator/prometheus]
        a2[catalog / checkout<br/>/metrics]
    end
    sm[ServiceMonitor] -.tells.-> prom
    a1 & a2 -->|scrape every 30s| prom[(Prometheus)]
    pods[pod logs] --> pt[Promtail] --> loki[(Loki)]
    prom --> graf[📈 Grafana]
    loki --> graf
    prom --> am[Alertmanager] -->|🔔| chat[Email / Chat]
    prom & loki --> lf[📊 Liveflow]
```

---

## 7. Secrets flow

```mermaid
flowchart LR
    pw[🔑 plain password<br/>on your laptop] --> ks[kubeseal<br/>encrypt with cluster's public key]
    ks --> ss[SealedSecret YAML<br/>safe to commit ✅]
    ss --> git[(public git)]
    git --> argo[ArgoCD] --> ctrl[Sealed Secrets controller<br/>decrypts with private key]
    ctrl --> sec[Kubernetes Secret] --> pod[pod env vars]
    style pw fill:#dc2626,color:#fff
    style ss fill:#16a34a,color:#fff
```
Only the cluster can decrypt. The private key is backed up **outside git**. Details → [[Secrets]].

---

## 8. How a server is built (automation)

```mermaid
flowchart LR
    vm[🆕 VM with Ubuntu] --> inv[add to<br/>inventory/hosts.ini]
    inv --> common[ansible: common.yml<br/>users · SSH · firewall · Docker]
    common --> role{role?}
    role -->|ci-01| r1[harbor.yml + jenkins.yml]
    role -->|dev-01| r2[dev-server.yml]
    role -->|k8s nodes| r3[k8s-cluster.yml]
    r3 --> plat[platform via ArgoCD<br/>MetalLB · ingress · cert-manager · Longhorn · Sealed Secrets]
    r1 & r2 & plat --> ready([✅ ready, identical every time])
```
Rule: **nobody installs things by hand on a server.** If you had to, put it in Ansible.

---

## 9. Design decisions

| Decision | Why |
|---|---|
| 100% on-prem | Project requirement → DynamoDB Local instead of AWS DynamoDB, Harbor instead of ECR. |
| Dev on Compose, stg/prod on Kubernetes | Dev is fast and cheap; staging must look exactly like prod. |
| GitOps (ArgoCD) | Git is the single truth, drift is fixed automatically, every deploy can be reverted. |
| Two repos | Jenkins tag commits in the same repo would trigger endless builds. |
| Manual prod sync | A person approves what customers will see. |
| Same image everywhere | What you tested is what you ship. |
| Liveflow | One screen for the whole path + the prod gate. |
