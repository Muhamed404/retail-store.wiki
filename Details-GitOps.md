<sub>DETAILS · you do not need this page to start</sub>

# GitOps and ArgoCD

> [!NOTE]
> **In short**
> - To deploy, change git — never the cluster.
> - staging syncs by itself; prod waits for the gate.
> - Rollback = put the previous tag back.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gitops-dark.svg">
  <img src="images/gitops.svg" alt="GitOps" width="100%">
</picture>

**GitOps = the cluster always matches what is in git.** To deploy you change git; you never `kubectl apply` by hand.

## Layout in retail-store-gitops
```
argocd/
  root-app.yaml            # app-of-apps: points at argocd/applications/
  projects/retail-store.yaml
  applications/
    platform.yaml          # metallb, ingress, cert-manager, longhorn, sealed-secrets
    monitoring.yaml        # kube-prometheus-stack, loki
    retail-store-stg.yaml  # auto-sync + self-heal
    retail-store-prod.yaml # NO auto-sync
helm/
  charts/<svc>/            # one chart per service + dynamodb-local
  retail-store/            # umbrella chart + ingress
  environments/values-stg.yaml, values-prod.yaml
```

## How a deploy happens
1. Jenkins commits a new tag to `values-stg.yaml`.
2. ArgoCD notices (polls every ~3 min, or webhook).
3. stg: syncs automatically → rolling update.
4. prod: shows **OutOfSync**. Liveflow shows the gate; an operator types `prod` and syncs.

## Rollback
- Prod: Liveflow → Releases → **Roll back** (Jenkins writes the older `vX.Y.Z` into `values-prod.yaml`) → gate → Sync.
- Staging: revert the tag commit in the gitops repo; ArgoCD syncs it by itself.

## Rules
- Don't edit resources in the cluster by hand – ArgoCD (selfHeal) will undo it on stg.
- Changes to charts → PR to gitops `main`, test with `helm template` first.



