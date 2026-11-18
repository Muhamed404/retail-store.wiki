# Onboarding (day 1)

1. Get added as collaborator on both repos.
2. Send your **public** SSH key to the lead → added to all servers.
3. Install: `git`, `docker`, `kubectl`, `helm`, `kubeseal`, `ansible`, `yq`, `argocd` CLI.
4. Clone both repos. Read both READMEs and this wiki: [[Architecture]], [[Tools]], [[Workflow]].
5. Run the shop locally: `cp .env.example .env && docker compose up -d --build` → http://localhost:8888.
6. Get kubeconfigs + vault password from the password manager (never by chat/email in plain text).
7. Take your first issue from the board.
