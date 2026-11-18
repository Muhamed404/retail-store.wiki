<sub>ACT 5 · CONTRIBUTE &nbsp;·&nbsp; CHAPTER 13 OF 13 &nbsp; ●●●●●●●●●●●●●</sub>

# 13. Your first task

> **In this chapter you will learn** how to get set up and ship your first change.

1. Get added as collaborator on both repos.
2. Send your **public** SSH key to the lead → added to all servers.
3. Install: `git`, `docker`, `kubectl`, `helm`, `kubeseal`, `ansible`, `yq`, `argocd` CLI.
4. Clone both repos. Read both READMEs and this wiki: [[Architecture|01-The-Big-Picture]], [[Tools|04-Tools-and-Why]], [[Workflow|06-Git-Workflow]].
5. Run the shop locally: `cp .env.example .env && docker compose up -d --build` → http://localhost:8888.
6. Get kubeconfigs + vault password from the password manager (never by chat/email in plain text).
7. Take your first issue from the board.

## Your first change, step by step
1. Pick an issue assigned to you on the [board](https://github.com/Muhamed404/retail-store/issues).
2. Read its **Why**, **Steps**, **How to check it** and **Done when** sections.
3. `git switch -c feat/<issue>-short-name` from `dev`.
4. Make the change, run the check commands from the issue.
5. Open a PR with `Closes #<issue>`, ask the track owner to review.
6. After merge, watch it in Jenkins and Liveflow.


> [!TIP]
> **Remember from this chapter**
> - Set up access and tools on day one.
> - Take an issue, follow its steps and “Done when” list.
> - Ask early — blocked is a normal status.

---

| [[← 12. When things break|12-When-Things-Break]] | [[Home]] | [[Back to Home →|Home]] |
|:---|:---:|---:|
