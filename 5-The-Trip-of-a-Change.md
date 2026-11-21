<sub>PAGE 5 OF 7</sub>

# A change’s trip

> [!NOTE]
> **In one line:** you change code on a branch, ask for a review, and after that the machines do the rest — except the last step to prod.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/git-flow-dark.svg">
  <img src="images/git-flow.svg" alt="Branches" width="100%">
</picture>

## What you do
1. Take a task. Make a branch.
2. Change the code. Test it on your laptop.
3. Open a **pull request** (a request to merge). Someone reviews it.

## What happens by itself
| When you merge into… | Then… |
|---|---|
| `dev` | Jenkins builds, checks and starts it on dev-01 |
| `staging` | Jenkins writes the new version into git. ArgoCD sees it and updates the staging cluster |
| `main` (prod) | nothing yet. Someone creates a release `vX.Y.Z` in Liveflow: Jenkins gives the image tested on staging that version name and writes it into git. ArgoCD **waits**. A person presses the button in Liveflow |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gitops-dark.svg">
  <img src="images/gitops.svg" alt="GitOps" width="100%">
</picture>

**The big idea (GitOps):** git is the truth. To change what runs, we change git. We never type commands on the cluster. If something is broken, we go back to the old version in git.

**More:** [[Git rules|Details-Git-Workflow]] · [[Jenkins steps|Details-CI-Pipelines]] · [[ArgoCD|Details-GitOps]]

---

| [[← The tools|4-The-Tools]] | [[Home]] | [[Staying healthy →|6-Staying-Healthy]] |
|:---|:---:|---:|
