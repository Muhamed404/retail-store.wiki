# Glossary

| Term | Meaning |
|---|---|
| Image | A packaged app (code + runtime) built from a Dockerfile |
| Registry | Server that stores images (Harbor) |
| Pod | One or more containers running together in Kubernetes |
| Deployment | Keeps N copies of a pod running and does rolling updates |
| Service | Stable internal name/IP for a set of pods |
| Ingress | Routes outside HTTP(S) traffic to services by hostname |
| HPA | Horizontal Pod Autoscaler – adds/removes pods by CPU |
| PVC | A request for a persistent disk |
| StorageClass | Which storage system provides disks (Longhorn) |
| Helm chart | Templated K8s YAML; values file fills it in |
| GitOps | Git is the truth; a tool (ArgoCD) makes the cluster match it |
| Sync / OutOfSync | ArgoCD applied git / git differs from the cluster |
| Gate | Manual approval before prod sync (Liveflow) |
| ServiceMonitor | Tells Prometheus what to scrape |
| Idempotent | Running it again changes nothing (Ansible goal) |
| Rolling update | Replace pods one by one, no downtime |
