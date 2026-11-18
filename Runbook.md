# Runbook

> Each section must be tested by someone who didn't write it (issue #40). Fill in the details as we build.

## Deploy
- dev: merge to `dev`. stg: merge to `staging`. prod: Jenkins `retail-store-prod` `ACTION=release VERSION=<sha>` → Liveflow gate → Sync.

## Rollback prod
1. Liveflow → Releases → Roll back, **or** Jenkins prod `ACTION=rollback`.
2. Open the gate and sync.
3. Check Grafana error rate is back to normal.

## A pod won't start
```bash
kubectl -n retail-store get pods
kubectl -n retail-store describe pod <pod>     # ImagePullBackOff? → Harbor/CA; Pending? → resources/PVC
kubectl -n retail-store logs <pod> --previous  # CrashLoop? → config/DB
```

## Restore a database
_TODO (issue #35): steps for MySQL / Postgres restore from backup._

## Rotate a secret
1. Change password in the target system.
2. Re-create SealedSecret for each cluster (see [[Secrets]]), PR, merge.
3. `kubectl -n retail-store rollout restart deploy/<svc>`.

## Add a new service
Dockerfile → compose entry → Jenkinsfiles service list → Helm chart → values-stg/prod → ServiceMonitor → Liveflow Deployments list.

## Rebuild a cluster
`ansible-playbook playbooks/k8s-cluster.yml --limit k8s_<env>` → install platform → **restore Sealed Secrets key** → apply `argocd/root-app.yaml`.

## Incident log
| Date | What | Cause | Fix |
|---|---|---|---|
