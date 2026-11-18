# Architecture

<p align="center"><img src="images/architecture-overview.svg" alt="Delivery path overview" width="100%"></p>

> [!TIP]
> **The whole system in one sentence:** a developer merges code → Jenkins builds **one** image → it reaches **dev** and **staging** automatically, and **prod** only after a person opens the gate in Liveflow.

### Colour code used in every diagram
| | Meaning |
|---|---|
| 🟦 **Blue** | stores something (git repo, image registry) |
| 🟩 **Green** | changes **automatically** |
| 🟥 **Red** | changes **only when a human decides** |
| ⬜ **White** | a tool that does work (Jenkins, ArgoCD…) |

### Read this page like a map – zoom in level by level
| Level | Question it answers | Section |
|---|---|---|
| 🛰️ 1 | What are the big pieces? | [System context](#level-1--system-context) |
| 🏙️ 2 | Where does each piece run? | [Machines](#level-2--machines) |
| 🚦 3 | What happens automatically when I merge? | [Automation flows](#level-3--automation-flows) |
| 🏠 4 | What's inside a cluster? | [Inside a cluster](#level-4--inside-a-cluster) |
| 🔍 5 | Traffic, monitoring, secrets, servers | [Cross-cutting](#level-5--cross-cutting-flows) |

---

## Level 1 – System context

```mermaid
flowchart LR
    dev([👩‍💻 Developer]):::tool -->|merge| app[(retail-store)]:::store
    app -->|webhook| J[⚙️ Jenkins]:::tool
    J -->|image| H[(🐳 Harbor)]:::store
    J -->|tag commit| G[(retail-store-gitops)]:::store
    J -->|compose up| D[dev]:::auto
    G --> A[🔄 ArgoCD]:::tool
    A -->|auto| S[staging]:::auto
    A -.->|🔒 gate| P[prod]:::human
    L[📊 Liveflow]:::tool -.->|watches| J & A & S & P
    classDef store fill:#1f6feb,color:#fff,stroke:#1a56c4
    classDef auto fill:#16a34a,color:#fff,stroke:#12813b
    classDef human fill:#dc2626,color:#fff,stroke:#b91c1c
    classDef tool fill:#fff,color:#0f172a,stroke:#94a3b8
    classDef note fill:#fef3c7,color:#78350f,stroke:#f59e0b
```

> [!NOTE]
> **Why two repos?** Jenkins commits image tags. If it committed into the app repo, every commit would start a new build → endless loop. The gitops repo is also the **history of every deploy**.

---

## Level 2 – Machines

```mermaid
flowchart TB
    subgraph CI["🖥️ ci-01 · 4 vCPU · 8 GB"]
        J[Jenkins]:::tool
        H[(Harbor)]:::store
    end
    subgraph DEV["🖥️ dev-01 · 4 vCPU · 8 GB"]
        C[Compose: 5 apps + 5 DBs]:::auto
        PM[Prometheus + cAdvisor]:::tool
    end
    subgraph STG["☸️ cluster-stg"]
        S1[stg-cp-01 · control plane]:::tool
        S2[stg-wk-01 · worker]:::auto
    end
    subgraph PROD["☸️ cluster-prod"]
        R1[prod-cp-01 · control plane]:::tool
        R2[prod-wk-01 · worker]:::human
    end
    J --> C
    J -.-> STG & PROD
    classDef store fill:#1f6feb,color:#fff,stroke:#1a56c4
    classDef auto fill:#16a34a,color:#fff,stroke:#12813b
    classDef human fill:#dc2626,color:#fff,stroke:#b91c1c
    classDef tool fill:#fff,color:#0f172a,stroke:#94a3b8
    classDef note fill:#fef3c7,color:#78350f,stroke:#f59e0b
```
Full specs, IPs, ports → [[Infrastructure]].

---

## Level 3 – Automation flows

### ⏱️ Life of one commit
```mermaid
timeline
    title From merge to production
    Merge to dev : Jenkins builds & scans (≈5 min) : deployed on dev-01 (≈2 min) : smoke test
    Merge to staging : image pushed : tag committed to gitops : ArgoCD syncs (≤3 min)
    Release : Jenkins prod job (VERSION) : ArgoCD shows OutOfSync : 🔒 waits for a human
    Gate opened : rolling update : metrics checked in Liveflow
```

### 🟩 dev – fully automatic
```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant J as Jenkins
    participant T as Trivy
    participant H as Harbor
    participant D as dev-01
    Dev->>J: merge into dev (webhook)
    J->>J: build 5 images · tag = git sha
    J->>T: scan
    alt ❌ CRITICAL found
        T-->>Dev: build fails – nothing deployed
    else ✅ clean
        J->>H: push
        J->>D: docker compose pull && up -d
        J->>D: curl every /health
        D-->>Dev: 🎉 live on dev
    end
```

### 🟩 staging – automatic through git
```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant J as Jenkins
    participant G as gitops repo
    participant A as ArgoCD
    participant K as cluster-stg
    Dev->>J: merge dev → staging
    J->>G: commit "stg: ui → a1b2c3d"
    A->>G: notices new commit
    A->>K: sync · rolling update
    K-->>A: Healthy ✅
    Note over A,K: someone edits the cluster by hand?<br/>ArgoCD self-heal restores git's version
```

### 🟥 prod – a human opens the gate
```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator
    participant J as Jenkins prod job
    participant G as gitops repo
    participant A as ArgoCD
    participant L as Liveflow
    participant K as cluster-prod
    Op->>J: ACTION=release VERSION=a1b2c3d
    J->>J: image exists in Harbor?
    J->>G: commit "prod: release a1b2c3d"
    A-->>L: OutOfSync
    L-->>Op: 🔒 a0f9e8d → a1b2c3d
    Op->>L: type "prod" + Sync
    L->>A: sync
    A->>K: rolling update · zero downtime
```

> [!IMPORTANT]
> **The same image moves through all three environments.** We never rebuild for prod – what was tested is exactly what ships.

### 🔥 When something goes wrong
```mermaid
flowchart TD
    E{What failed?}:::note
    E -->|build / scan| B[Jenkins red ❌<br/>nothing deployed]:::tool
    E -->|smoke test on dev| SM[build red · fix & re-merge]:::tool
    E -->|pods unhealthy on stg| SH[ArgoCD Degraded<br/>old pods keep serving]:::auto
    E -->|errors after prod release| RB[Roll back]:::human
    RB --> R1[Liveflow → Releases → Roll back]:::tool
    RB --> R2[Jenkins ACTION=rollback]:::tool
    R1 & R2 --> GT[🔒 gate → Sync]:::human --> OK([✅ previous version live])
    classDef store fill:#1f6feb,color:#fff,stroke:#1a56c4
    classDef auto fill:#16a34a,color:#fff,stroke:#12813b
    classDef human fill:#dc2626,color:#fff,stroke:#b91c1c
    classDef tool fill:#fff,color:#0f172a,stroke:#94a3b8
    classDef note fill:#fef3c7,color:#78350f,stroke:#f59e0b
```

---

## Level 4 – Inside a cluster

```mermaid
flowchart TB
    ing[ingress-nginx]:::tool --> ui
    subgraph ns["namespace: retail-store"]
        ui[ui · Java]:::auto
        ui --> catalog[catalog · Go]:::auto & cart[cart · Java]:::auto & orders[orders · Java]:::auto & checkout[checkout · NestJS]:::auto
        checkout --> orders
        catalog --> mysql[(MySQL)]:::store
        cart --> ddb[(DynamoDB Local)]:::store
        orders --> pg[(Postgres)]:::store
        orders --> mq[[RabbitMQ]]:::store
        checkout --> redis[(Redis)]:::store
    end
    mysql & ddb & pg & mq & redis -.-> lh[(💾 Longhorn)]:::store
    classDef store fill:#1f6feb,color:#fff,stroke:#1a56c4
    classDef auto fill:#16a34a,color:#fff,stroke:#12813b
    classDef human fill:#dc2626,color:#fff,stroke:#b91c1c
    classDef tool fill:#fff,color:#0f172a,stroke:#94a3b8
    classDef note fill:#fef3c7,color:#78350f,stroke:#f59e0b
```

<details>
<summary><b>What every app pod must have</b> (click)</summary>

| Rule | Why |
|---|---|
| readiness + liveness probe | no traffic before ready; restart if stuck |
| CPU / memory requests + limits | scheduler places it correctly; one pod can't starve others |
| `runAsNonRoot` | a compromised container isn't root |
| HPA at 70% CPU | more pods under load |
| label `app.kubernetes.io/name` | Prometheus and Liveflow find it |
| prod: PodDisruptionBudget | node maintenance never takes all pods down |
</details>

---

## Level 5 – Cross-cutting flows

### 🌐 How a browser reaches the shop
```mermaid
flowchart LR
    U([🧑 Browser]):::tool --> DNS[DNS<br/>shop.stg.domain]:::tool --> M[MetalLB<br/>real LAN IP]:::tool --> I[ingress-nginx<br/>route by hostname]:::tool --> UI[ui pods]:::auto
    CM[cert-manager]:::tool -.->|HTTPS cert| I
    classDef store fill:#1f6feb,color:#fff,stroke:#1a56c4
    classDef auto fill:#16a34a,color:#fff,stroke:#12813b
    classDef human fill:#dc2626,color:#fff,stroke:#b91c1c
    classDef tool fill:#fff,color:#0f172a,stroke:#94a3b8
    classDef note fill:#fef3c7,color:#78350f,stroke:#f59e0b
```

### 📈 Monitoring
```mermaid
flowchart LR
    APP[5 services<br/>/metrics]:::auto -->|scrape 30s| PR[(Prometheus)]:::store
    LOG[pod logs]:::auto --> PT[Promtail]:::tool --> LO[(Loki)]:::store
    PR & LO --> GR[Grafana]:::tool
    PR --> AM[Alertmanager]:::tool -->|🔔| CH[chat / email]:::human
    PR & LO --> LF[Liveflow]:::tool
    classDef store fill:#1f6feb,color:#fff,stroke:#1a56c4
    classDef auto fill:#16a34a,color:#fff,stroke:#12813b
    classDef human fill:#dc2626,color:#fff,stroke:#b91c1c
    classDef tool fill:#fff,color:#0f172a,stroke:#94a3b8
    classDef note fill:#fef3c7,color:#78350f,stroke:#f59e0b
```

### 🔑 Secrets
```mermaid
flowchart LR
    PW[plain password<br/>laptop only]:::human --> KS[kubeseal]:::tool --> SS[SealedSecret<br/>safe in public git]:::auto --> AR[ArgoCD]:::tool --> CT[controller decrypts]:::tool --> SEC[K8s Secret → pod]:::store
    classDef store fill:#1f6feb,color:#fff,stroke:#1a56c4
    classDef auto fill:#16a34a,color:#fff,stroke:#12813b
    classDef human fill:#dc2626,color:#fff,stroke:#b91c1c
    classDef tool fill:#fff,color:#0f172a,stroke:#94a3b8
    classDef note fill:#fef3c7,color:#78350f,stroke:#f59e0b
```

> [!WARNING]
> The Sealed Secrets **private key** is the only way to decrypt. It is backed up **outside git**. Lose it and every secret must be recreated.

### 🛠️ How a server is built
```mermaid
flowchart LR
    VM[new Ubuntu VM]:::tool --> INV[inventory/hosts.ini]:::store --> CO[common.yml<br/>users · SSH · firewall · Docker]:::auto
    CO --> R{role}:::note
    R -->|ci-01| A1[harbor.yml + jenkins.yml]:::auto
    R -->|dev-01| A2[dev-server.yml]:::auto
    R -->|k8s| A3[k8s-cluster.yml → platform]:::auto
    A1 & A2 & A3 --> OK([✅ identical every time])
    classDef store fill:#1f6feb,color:#fff,stroke:#1a56c4
    classDef auto fill:#16a34a,color:#fff,stroke:#12813b
    classDef human fill:#dc2626,color:#fff,stroke:#b91c1c
    classDef tool fill:#fff,color:#0f172a,stroke:#94a3b8
    classDef note fill:#fef3c7,color:#78350f,stroke:#f59e0b
```

---

## Design decisions

<details open>
<summary><b>Why it is built this way</b></summary>

| Decision | Why | Alternative we rejected |
|---|---|---|
| 100% on-prem | project requirement | AWS (DynamoDB, ECR) |
| Compose for dev | fast, one VM | a third K8s cluster |
| Kubernetes for stg + prod | staging = prod | VMs with systemd |
| GitOps / ArgoCD | git = truth, drift auto-fixed, revertable | `kubectl apply` from Jenkins |
| Two repos | no tag-commit loops | one mono-repo |
| Manual prod sync | human approves | auto-deploy to prod |
| Build once | tested = shipped | rebuild per env |
</details>

**Related pages:** [[Tools]] · [[Infrastructure]] · [[CI-CD Pipelines|CI-CD-Pipelines]] · [[GitOps]] · [[Secrets]] · [[Monitoring]]
