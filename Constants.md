<sub>REFERENCE · the single source of truth for every name, number and address</sub>

# Constants

> [!IMPORTANT]
> **Every name, IP, port and label in the project comes from this page.** Code, Ansible, Helm, Jenkins and Liveflow copy from here, never the other way round.
> To change a value: change it **here first** (in the same PR as the code), then everywhere it is used.

Legend: ✅ **decided** · 🟡 **DECIDE** — a proposed value, confirmed in Phase 0 ([#52](https://github.com/Muhamed404/retail-store/issues/52)). Until confirmed, use the proposed value.

---

## 1. Network 🟡

| Constant | Value | Status |
|---|---|---|
| Internal domain | `retail.internal` | 🟡 `.internal` is reserved for private networks, it never clashes with a real domain |
| LAN subnet | `192.168.2.0/24` | 🟡 confirm with the network owner |
| Gateway | `192.168.2.1` | 🟡 |
| DNS server | `192.168.2.53` (`dns-01`, BIND9) | ✅ our own, answers for `retail.internal` ([#53](https://github.com/Muhamed404/retail-store/issues/53)) |
| DNS forwarder | `192.168.2.1` (the router) | 🟡 everything that is not `retail.internal` |
| DHCP pool (set on the modem) | `192.168.2.100 – 192.168.2.199` | 🟡 modems default to `.2–.254`: shrink it, so nobody is given our static IPs (`.5–.54`) or the MetalLB ranges (`.200–.219`) |
| Modem | normal DSL modem, LAN set to `192.168.2.0/24` | 🟡 `192.168.1.x` is the most common home subnet and would clash over Tailscale, so it is changed. `192.168.2.x` is rarer but some routers use it: if a team member's home network is also `192.168.2.0/24`, tell us before Phase 1 |
| MetalLB pool — staging | `192.168.2.200 – 192.168.2.209` | 🟡 |
| MetalLB pool — prod | `192.168.2.210 – 192.168.2.219` | 🟡 |
| Pod CIDR (both clusters) | `10.244.0.0/16` | ✅ |
| Service CIDR (both clusters) | `10.96.0.0/12` | ✅ |
| Cluster DNS domain | `cluster.local` | ✅ |

> [!WARNING]
> **Calico's default pod CIDR is `192.168.0.0/16` — it overlaps our LAN.** Always pass `--pod-network-cidr=10.244.0.0/16` to `kubeadm init` and set the same in the CNI. Docker on the servers uses `172.17–172.21.x`; our CIDRs stay away from it.

## 2. Machines 🟡 (IPs)

| Hostname | IP | Role | OS |
|---|---|---|---|
| `esxi-01` | `192.168.2.5` | **VMware ESXi host — every VM below runs on it** | ESXi |
| `dns-01` | `192.168.2.53` | DNS server (BIND9) for `retail.internal` | Ubuntu 24.04 LTS |
| `vpn-01` | `192.168.2.54` | Tailscale subnet router (remote access) | Ubuntu 24.04 LTS |
| `dev-01` | `192.168.2.10` | Compose stack + Prometheus/cAdvisor | Ubuntu 24.04 LTS |
| `ci-01` | `192.168.2.11` | Jenkins + Harbor | Ubuntu 24.04 LTS |
| `stg-cp-01` | `192.168.2.20` | cluster-stg control plane | Ubuntu 24.04 LTS |
| `stg-wk-01` | `192.168.2.21` | cluster-stg worker | Ubuntu 24.04 LTS |
| `prod-cp-01` | `192.168.2.30` | cluster-prod control plane | Ubuntu 24.04 LTS |
| `prod-wk-01` | `192.168.2.31` | cluster-prod worker | Ubuntu 24.04 LTS |
| `prod-wk-02` *(optional)* | `192.168.2.32` | 2nd prod worker | Ubuntu 24.04 LTS |
| `liveflow-01` | `192.168.2.40` | Liveflow | Ubuntu 24.04 LTS |

Rule ✅: **static IPs**, hostname = the name above, timezone **UTC**, resolver `192.168.2.53` + search domain `retail.internal` on every server. Sizes: [[Machines details|Details-Machines]].

## 3. DNS names ✅ (pattern) · 🟡 (domain)

| Name | Points to |
|---|---|
| `<hostname>.retail.internal` | every machine in §2 (e.g. `ci-01.retail.internal`) |
| `harbor.retail.internal` | `ci-01` |
| `jenkins.retail.internal` | `ci-01` |
| `shop.dev.retail.internal` | `dev-01` (port `8888`) |
| `*.stg.retail.internal` | staging ingress IP (`192.168.2.200`) |
| `shop.retail.internal` | prod ingress IP (`192.168.2.210`) — **the real shop** |
| `*.prod.retail.internal` | prod ingress IP (`192.168.2.210`) — tools |
| `liveflow.retail.internal` | `liveflow-01` |

Shop: `shop.stg.retail.internal` (staging) and `shop.retail.internal` (prod). Tools in each cluster: `argocd.stg…` (one ArgoCD for both), `grafana.<env>…`, `prometheus.<env>…`, `longhorn.<env>…` — `<env>` is `stg` or `prod`.

In other pages `<domain>` means this internal domain.

## 4. Git ✅

| Constant | Value |
|---|---|
| Repos | `Muhamed404/retail-store` (app) · `Muhamed404/retail-store-gitops` (deploy state) |
| Long-lived branches | `dev` · `staging` · `main` (gitops repo: `main` only) |
| Work branches | `feat/<issue>-<short-name>` · `fix/<issue>-<short-name>` · `docs/<issue>-<short-name>` |
| Release tags | `vMAJOR.MINOR.PATCH` (e.g. `v1.2.0`), on `main`, created by Liveflow |
| Bot commits in gitops | `stg: <svc> → <sha>` · `prod: release vX.Y.Z` · `prod: rollback to vX.Y.Z` |

## 5. Kubernetes ✅

| Constant | Value |
|---|---|
| Cluster names | `cluster-stg` · `cluster-prod` |
| App namespace | `retail-store` (same name in both clusters) |
| Platform namespaces | `metallb-system` · `ingress-nginx` · `cert-manager` · `longhorn-system` · `kube-system` (Sealed Secrets) · `argocd` · `monitoring` |
| Kubernetes version | 🟡 latest supported minor at install time, **same on both clusters**, written here once installed |

### Workload names and ports

| Service | Deployment / Service name | Port | Health | Metrics |
|---|---|---|---|---|
| UI | `ui` | `8080` | `/actuator/health` | `/actuator/prometheus` |
| Catalog | `catalog` | `8080` | `/health` | `/metrics` |
| Cart | `cart` | `8080` | `/actuator/health` | `/actuator/prometheus` |
| Orders | `orders` | `8080` | `/actuator/health` | `/actuator/prometheus` |
| Checkout | `checkout` | `8080` | `/health` | `/metrics` |

Every Service keeps port `8080` → services call each other as `http://<name>:8080` (e.g. `http://catalog:8080`), the same in Compose and Kubernetes.

### Databases (StatefulSet + Service name = Compose service name)

| Name | Image | Port | Used by | PVC (Longhorn) |
|---|---|---|---|---|
| `catalog-db` | `mysql:8` | `3306` | catalog | `5Gi` |
| `carts-db` | `amazon/dynamodb-local` | `8000` | cart | `2Gi` |
| `orders-db` | `postgres:16` | `5432` | orders | `5Gi` |
| `rabbitmq` | `rabbitmq:3-management` | `5672` (UI `15672`) | orders | `2Gi` |
| `checkout-redis` | `redis:7` | `6379` | checkout | `1Gi` |

Database names / users: `catalogdb` / `catalog_user` · `orders` / `orders_user`. Passwords: only in secrets (section 9).

### Labels — on every object the chart creates

| Label | Value | Example |
|---|---|---|
| `app.kubernetes.io/name` | the workload name | `catalog` |
| `app.kubernetes.io/instance` | `retail-store` | `retail-store` |
| `app.kubernetes.io/part-of` | `retail-store` | `retail-store` |
| `app.kubernetes.io/component` | `frontend` · `backend` · `database` · `queue` | `backend` |
| `app.kubernetes.io/version` | the image tag | `a1b2c3d` / `v1.2.0` |
| `app.kubernetes.io/managed-by` | `Helm` (set by Helm) | |

> [!NOTE]
> **Selectors use only `app.kubernetes.io/name` + `app.kubernetes.io/instance`.** Selectors can never change after creation — never put `version` in a selector. Prometheus, Liveflow and NetworkPolicies select by `app.kubernetes.io/name`.

### Default sizes

| | staging | prod |
|---|---|---|
| Java services (ui, cart, orders) | requests `250m` / `512Mi` · limit memory `1Gi` | same |
| Go / Node (catalog, checkout) | requests `100m` / `128Mi` · limit memory `256Mi` | same |
| Replicas | `1` | `2` |
| HPA | min `1`, max `3`, CPU `70%` | min `2`, max `6`, CPU `70%` |
| PodDisruptionBudget | — | `minAvailable: 1` |

Phase 8 (#38) tunes these from real load; the result is written back here.

## 6. Images and registry ✅

| Constant | Value |
|---|---|
| Registry | `harbor.retail.internal` |
| Harbor project | `retail-store` (private) |
| Image name | `harbor.retail.internal/retail-store/<service>` |
| Tag on dev / staging | short git sha, 7 chars (`a1b2c3d`) |
| Tag on prod | `vX.Y.Z` = **the same image** re-tagged (#34) |
| Never | `latest` on staging / prod |
| Container user | uid `1000` (non-root) |
| Retention | keep the last 20 tags per image |

## 7. Docker Compose (dev) ✅

| Constant | Value |
|---|---|
| Project name | `retail-store` |
| Folder on dev-01 | `/opt/retail-store` (owner `deploy`) |
| Published ports | `ui` → `8888` · Prometheus → `9090` · everything else internal |

## 8. Helm and ArgoCD ✅

| Constant | Value |
|---|---|
| Umbrella chart / release | `retail-store` |
| Values per env | `helm/environments/values-stg.yaml` · `values-prod.yaml` |
| Image tag key | `<service>.image.tag` (the only key Jenkins edits) |
| ArgoCD project | `retail-store` |
| ArgoCD applications | `root` · `platform` · `monitoring` · `retail-store-stg` (auto + self-heal) · `retail-store-prod` (**manual**) |

## 9. Secrets ✅ (names) — values never in git

| Secret (namespace `retail-store`) | Keys |
|---|---|
| `catalog-db-credentials` | `username`, `password` |
| `orders-db-credentials` | `username`, `password` |
| `rabbitmq-credentials` | `username`, `password` |
| `harbor-pull` | docker registry secret (type `kubernetes.io/dockerconfigjson`) |
| Ansible vault: `tailscale_authkey` | Tailscale auth key for `vpn-01` (tag `tag:lab-router`) |

Not secrets (go in a ConfigMap): `AWS_ACCESS_KEY_ID=dummy`, `AWS_SECRET_ACCESS_KEY=dummy` for cart ([why](https://github.com/Muhamed404/retail-store/blob/main/src/cart/README.md)).
In git they exist only as **SealedSecrets**. Server secrets live in `ansible/group_vars/vault.yml` (ansible-vault).

## 10. Jenkins ✅

| Constant | Value |
|---|---|
| Jobs | `retail-store-dev` · `retail-store-staging` · `retail-store-prod` · `retail-store-k6` |
| Credential IDs | `harbor-robot` · `dev-ssh-key` · `github-bot` · *(Phase 9)* `cosign-key` |
| Prod job parameters | `VERSION`, `ACTION` (`release` \| `rollback`) |
| k6 job parameters | `TARGET_URL`, `VUS`, `DURATION` |

## 11. Accounts ✅

| Where | Account | For |
|---|---|---|
| Linux (all servers) | one user per team member (first name, lowercase) | people, SSH keys only |
| Linux (`dev-01`) | `deploy` | Jenkins deploys, no sudo |
| Jenkins | `liveflow` | Liveflow reads + triggers |
| ArgoCD | `liveflow` | Liveflow reads + syncs |
| Kubernetes | ServiceAccount `liveflow` in `retail-store` | Liveflow reads (read-only) |
| GitHub | bot token (`github-bot`) | Jenkins pushes tags to gitops |
| Harbor | robot account `robot$retail-store+jenkins` | push / pull |
| Tailscale | one account per team member, in `group:devops` | remote access |

## 12. Monitoring ✅

| Constant | Value |
|---|---|
| Namespace | `monitoring` |
| Retention | Prometheus `15d` · Loki `7d` |
| ServiceMonitor | one per service, port name `http` |
| Dashboard UIDs | `retail-overview` · `retail-services` · `retail-kubernetes` |
| Alert names | `PodCrashLooping` · `High5xxRate` · `HighLatencyP95` · `NodeDiskAlmostFull` · `PVCAlmostFull` |

## 13. Liveflow ✅

| Constant | Value |
|---|---|
| App id / name | `retail-store` / `Retail Store` |
| Deployments (staging, prod) | `ui, catalog, cart, orders, checkout` (ui first = main service) |
| Integration ids | `github` · `jenkins` · `argocd` · `prom-dev` · `prom-stg` · `prom-prod` · `loki-stg` · `loki-prod` · `grafana-stg` · `grafana-prod` |
| Full settings | [Liveflow guide · retail-store example](https://github.com/Muhamed404/liveflow/wiki/Example-Retail-Store) |

## 14. Remote access — Tailscale ✅

| Constant | Value |
|---|---|
| Subnet router | `vpn-01` (`192.168.2.54`), tag `tag:lab-router`, key expiry **disabled** |
| Advertised route | `192.168.2.0/24` (auto-approved for `tag:lab-router`) |
| Who can reach the lab | `group:devops` (the three team members) |
| Split DNS | `retail.internal` → `192.168.2.53` (`dns-01`) |
| ACL in git | `retail-store-gitops/tailscale/policy.hujson` |
| Ports opened on the DSL modem | **none** |
| Linux laptops | `sudo tailscale up --accept-routes` (others accept routes by default) |

Setup: [#54](https://github.com/Muhamed404/retail-store/issues/54).
