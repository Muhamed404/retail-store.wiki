<sub>ACT 4 · RUN IT &nbsp;·&nbsp; CHAPTER 9 OF 13 &nbsp; ●●●●●●●●●○○○○</sub>

# 9. The platform

> **In this chapter you will learn** the layers inside each Kubernetes cluster and how traffic gets in.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/platform-dark.svg">
  <img src="images/platform.svg" alt="Platform layers" width="100%">
</picture>

## How a browser reaches the shop
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/traffic-dark.svg">
  <img src="images/traffic.svg" alt="Traffic" width="100%">
</picture>

## How a server is built
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/server-build-dark.svg">
  <img src="images/server-build.svg" alt="Server build" width="100%">
</picture>

Every cluster gets the same base components, in this order:

| # | Component | Why it's needed on-prem | Check |
|---|---|---|---|
| 1 | CNI (Calico/Flannel) | Pod networking | `kubectl get nodes` Ready |
| 2 | **MetalLB** | Clouds give a load balancer IP; we don't have one. MetalLB hands out IPs from a reserved LAN range. | `kubectl -n ingress-nginx get svc` has EXTERNAL-IP |
| 3 | **ingress-nginx** | One IP, many hostnames (shop, grafana, argocd) | `curl -H 'Host: x' http://<ip>` → 404 nginx |
| 4 | **cert-manager** | Automatic HTTPS certs from our internal CA | `kubectl get certificate -A` READY |
| 5 | **Longhorn** | Persistent, replicated disks for DBs using node disks | PVC Bound, data survives pod delete |
| 6 | **Sealed Secrets** | Encrypted secrets that can live in public git | sealed secret → real Secret |
| 7 | ArgoCD | GitOps | apps Synced/Healthy |
| 8 | Monitoring | Prometheus, Grafana, Loki | targets UP |

## Standards for every workload
- Labels: `app.kubernetes.io/name: <svc>` (monitoring + Liveflow depend on it).
- `resources.requests` and `limits` always set.
- `readinessProbe` + `livenessProbe` on the health URL.
- `securityContext.runAsNonRoot: true`.
- Namespace: `retail-store`. Monitoring: `monitoring`.
- prod: PodDisruptionBudget `minAvailable: 1`, HPA min 2.

## Useful commands
```bash
kubectl config use-context stg            # or prod
kubectl -n retail-store get pods,svc,ingress,hpa
kubectl -n retail-store logs deploy/orders -f
kubectl -n retail-store describe pod <pod>   # why it's not starting
kubectl -n retail-store rollout status deploy/ui
```


> [!TIP]
> **Remember from this chapter**
> - Installed bottom-up: machines → Kubernetes → traffic → storage → GitOps → apps.
> - MetalLB + ingress + cert-manager replace a cloud load balancer.
> - Every workload follows the same rules.

---

| [[← 8. Deploy (GitOps)|08-Deploy-GitOps]] | [[Home]] | [[10. Secrets →|10-Secrets]] |
|:---|:---:|---:|
