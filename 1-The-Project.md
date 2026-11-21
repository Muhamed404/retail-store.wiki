<sub>PAGE 1 OF 7</sub>

# The project

> [!NOTE]
> **In one line:** a small online shop is already written. **Our job is the road** that takes each new version of it from a developer’s laptop to real users — safely, and without people doing it by hand.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/delivery-path-dark.svg">
  <img src="images/delivery-path.svg" alt="The path" width="100%">
</picture>

## The road, in 5 steps
| Step | What happens | Tool |
|---|---|---|
| 1 | A developer saves a change in git | GitHub |
| 2 | The change is turned into a package (an “image”) and checked | Jenkins |
| 3 | The package is stored | Harbor |
| 4 | The package is started on a server | Compose / Kubernetes |
| 5 | We watch that it works | Prometheus, Grafana, Liveflow |

## 3 places the shop runs
| Place | For | Updates |
|---|---|---|
| **dev** | developers testing | by itself |
| **staging** | a rehearsal, same as prod | by itself |
| **prod** | real users | **only when a person presses a button** (in Liveflow) |

> [!IMPORTANT]
> Prod never changes by itself. A person always decides.

**More:** [[Why we built it this way|Details-Design-Decisions]]

---

| [[← Home|Home]] | [[Home]] | [[The shop →|2-The-Shop]] |
|:---|:---:|---:|
