<sub>ACT 3 · SHIP A CHANGE &nbsp;·&nbsp; CHAPTER 6 OF 13 &nbsp; ●●●●●●○○○○○○○</sub>

# 6. Git workflow

> **In this chapter you will learn** how to take a task, branch, open a PR and promote it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/git-flow-dark.svg">
  <img src="images/git-flow.svg" alt="Branches" width="100%">
</picture>

## 1. Pick a task
- Board: GitHub issues / Project. Take an issue assigned to you, move it to **In progress**.
- One issue = one PR ideally.

## 2. Branch
```bash
git switch dev && git pull
git switch -c feat/14-jenkinsfile-dev
```
Names: `feat/<issue>-name`, `fix/<issue>-name`, `docs/<issue>-name`.

## 3. Commit
Small commits, clear messages: `jenkins: add smoke test stage (#14)`.
Before pushing: no `.env`, no keys, no kubeconfig (`git diff --cached`).

## 4. Pull request
- Target: `dev` (app repo) or `main` (gitops repo).
- Body: what, why, how you tested, `Closes #14`.
- 1 reviewer (the person whose track it touches). Reviewer runs the "How to check it" commands from the issue.

## 5. Promotion
```
feature branch ─PR─▶ dev ──(auto)──▶ dev-01
                     dev ─PR─▶ staging ──(Jenkins bumps tag)──▶ ArgoCD ──▶ cluster-stg
                 staging ─PR─▶ main ──▶ Jenkins prod job (VERSION) ──▶ ArgoCD OutOfSync ──▶ Liveflow gate ──▶ cluster-prod
```

## 6. Done
Issue closes when the PR merges. Check all "Done when" boxes first.

## Branch protection
| Branch | PR required | Approvals | Force push |
|---|---|---|---|
| dev | yes | 0 | no |
| staging | yes | 1 | no |
| main | yes | 1 | no |

## Weekly rhythm (suggestion)
- **Sun/Mon:** 30 min planning – pick the week's issues.
- **Daily:** 10 min async update in chat: done / doing / blocked.
- **Thu:** demo what got merged, update the wiki.


> [!TIP]
> **Remember from this chapter**
> - Every change = issue + branch + PR.
> - PRs move code dev → staging → main.
> - Automation does everything after the merge.

---

| [[← 5. Environments|05-Environments]] | [[Home]] | [[7. Build (CI) →|07-Build-CI]] |
|:---|:---:|---:|
