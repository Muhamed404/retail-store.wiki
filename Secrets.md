# Secrets

**Both repos are public. A secret in git = a leaked secret, even if deleted later.**

| Secret type | Where it lives | Tool |
|---|---|---|
| App passwords in K8s (DB, RabbitMQ) | git, **encrypted** as SealedSecret | Sealed Secrets |
| Server passwords used by Ansible (Harbor admin…) | git, encrypted | `ansible-vault` |
| Jenkins → Harbor/GitHub/SSH | Jenkins credentials store | Jenkins |
| Dev server `.env` | on dev-01 only, `/opt/retail-store/.env` | Ansible (from vault) |
| kubeconfigs, Sealed Secrets private keys, vault password | team password manager, **never git** | – |

## Create a sealed secret
```bash
kubectl -n retail-store create secret generic catalog-db \
  --from-literal=password='CHANGE_ME' --dry-run=client -o yaml \
| kubeseal --context stg -o yaml > helm/charts/catalog/sealed/catalog-db-stg.yaml
```
Each cluster has its **own key** → seal separately for stg and prod.

## If a secret leaks
1. Rotate it immediately (new password in the system).
2. Re-seal / update Jenkins credential.
3. Note it in the [[Runbook]] log. Rewriting git history does not "un-leak" it.

`.gitignore` already blocks `.env*`, `*.key`, `kubeconfig`, `k8s/**/secret.yaml`.
