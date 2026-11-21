# Team & tasks

Tasks: [Issues](https://github.com/Muhamed404/retail-store/issues) · [Milestones](https://github.com/Muhamed404/retail-store/milestones)

## Tracks
| Track | Label | Scope | Owner |
|---|---|---|---|
| A – App & CI | `track:A-app-ci` | Dockerfiles, Compose, Jenkins, Trivy, k6, Liveflow wiring | _TBD_ |
| B – Infra | `track:B-infra` | VMs, Ansible, Harbor, Jenkins install, K8s, platform, backups | _TBD_ |
| C – GitOps & Monitoring | `track:C-gitops-monitoring` | K8s YAML, Helm, ArgoCD, Prometheus, Grafana, Loki, alerts | _TBD_ |
| Manager | – | Priorities, reviews, unblocking, demo | Project lead |

## Timeline
| Phase | Due | Main track |
|---|---|---|
| 0 Setup | 27 Nov 2026 | all |
| 1 Containers | 4 Dec | A |
| 2 Servers & CI | 18 Dec | B + A |
| 3 Staging cluster | 1 Jan 2027 | B, then C |
| 4 Helm & ArgoCD | 15 Jan | C + A |
| 5 Monitoring | 15 Jan | C |
| 6 Production | 29 Jan | B + C + A |
| 7 Load test & demo | 5 Feb | all |
| 8 Hardening (optional) | 26 Feb | all |

Phases 1 and 2 overlap: track B builds servers while A writes Dockerfiles.
