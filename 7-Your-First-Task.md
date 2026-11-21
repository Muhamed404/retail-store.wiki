<sub>PAGE 7 OF 7</sub>

# Your first task

> [!NOTE]
> **In one line:** pick an issue, follow its steps, check it works, open a pull request.

## Day one
1. Ask to be added to both repos. Send your **public** SSH key.
2. Install `git`, `docker`, `kubectl`, `helm`, `ansible`.
3. Run the shop on your laptop: `cp .env.example .env && docker compose up -d --build`

## For every task
1. Open your issue. Read **Why**, **Steps**, **How to check it** and **Done when**.
2. Make a branch: `git switch -c feat/<issue>-short-name`
3. Do the steps. Run the check commands.
4. Open a pull request. Write `Closes #<issue>`.
5. Ask someone to review it.

## 4 rules
> [!IMPORTANT]
> 1. **No password, token or key in git.** Never.
> 2. **Every change has an issue and a pull request.**
> 3. **Prod changes only when a person presses the button.**
> 4. **If you did something by hand, write it down** (in code or in the runbook).

Stuck? Say so early. “Blocked” is a normal status.

**More:** [[Full onboarding checklist|Details-Onboarding]] · [[The plan|The-Plan]]

---

| [[← Staying healthy|6-Staying-Healthy]] | [[Home]] | [[The plan →|The-Plan]] |
|:---|:---:|---:|
