# Architecture

## Big picture
```
 Developer ──PR──▶ GitHub: retail-store ──webhook──▶ Jenkins ──push image──▶ Harbor
                                                        │
              ┌─────────────── dev ─────────────────────┤ SSH + docker compose
              ▼                                         │
        dev-01 (Compose)                                │ commit image tag
                                                        ▼
                                        GitHub: retail-store-gitops
                                                        │ watched by
                                                        ▼
                                                     ArgoCD
                                     auto-sync ┌────────┴────────┐ manual sync (gate)
                                               ▼                 ▼
                                         cluster-stg        cluster-prod
                                               │                 │
                           Prometheus · Grafana · Loki · Alertmanager (in each cluster)
                                               │
                                           Liveflow  ◀── reads Jenkins, ArgoCD, K8s, Prometheus, Loki
```

## Inside one cluster
```
           LAN ──▶ MetalLB IP ──▶ ingress-nginx (TLS by cert-manager)
                                         │ shop.<env>.<domain>
                                         ▼
                                        ui
                     ┌──────────┬────────┼─────────┐
                     ▼          ▼        ▼         ▼
                  catalog     cart     orders   checkout
                     │          │       │  │        │
                   MySQL   DynamoDB  Postgres RabbitMQ  Redis
                             Local
           (all databases on Longhorn volumes, all secrets from Sealed Secrets)
```

## Key design decisions
| Decision | Why |
|---|---|
| 100% on-prem | Project requirement. No AWS services → DynamoDB Local instead of DynamoDB. |
| Dev on Compose, stg/prod on Kubernetes | Dev must be fast and cheap; stg must be identical to prod. |
| GitOps (ArgoCD) instead of `kubectl apply` from Jenkins | Git is the single source of truth, drift is auto-fixed, every deploy is a commit you can revert. |
| Two repos | Avoid Jenkins tag-commit loops; separate app code from deploy state. |
| Manual sync in prod | A human decision (Liveflow gate) before customers see a change. |
| Liveflow as the dashboard | One screen for the whole path. Separate app with its own CI/CD. |
