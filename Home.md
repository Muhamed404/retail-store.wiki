# Retail Store – DevOps Wiki

Everything about **how retail-store is built, shipped, run and watched** on our own (on-prem) servers.
The application code comes from the upstream AWS sample; **all the DevOps around it is ours**.

| Start here | |
|---|---|
| New to the project? | [[Onboarding]] |
| What runs where? | [[Architecture]] · [[Infrastructure]] · [[Environments]] |
| Which tool and why? | [[Tools]] |
| How do I ship a change? | [[Workflow]] · [[CI-CD Pipelines\|CI-CD-Pipelines]] · [[GitOps]] |
| Kubernetes platform | [[Kubernetes Platform\|Kubernetes-Platform]] · [[Secrets]] |
| Monitoring | [[Monitoring]] |
| The app itself | [[Services]] |
| Something is broken | [[Runbook]] |
| Who does what | [[Team and Tasks\|Team-and-Tasks]] |
| Words you don't know | [[Glossary]] |

## The two repos
| Repo | Contains | Who changes it |
|---|---|---|
| [retail-store](https://github.com/Muhamed404/retail-store) | App source, Dockerfiles, `docker-compose.yml`, Jenkinsfiles, k6 | Developers + Jenkins reads it |
| [retail-store-gitops](https://github.com/Muhamed404/retail-store-gitops) | Ansible, platform, Helm, ArgoCD, monitoring | Us + the Jenkins bot (image tags only) |

Why two? Jenkins commits new image tags to the gitops repo. If that were the same repo, every tag commit would trigger a new build → endless loop. It also keeps "what the code is" apart from "what is deployed where". See [[GitOps]].

## Rules that never change
1. **Nothing secret in git.** Both repos are public. Use [[Secrets]] (Sealed Secrets / ansible-vault / Jenkins credentials).
2. **Every change is a PR linked to an issue** (`Closes #N`).
3. **Prod is never automatic.** A person opens the gate in Liveflow.
4. **If you did it by hand, write it in code or in the [[Runbook]].**
