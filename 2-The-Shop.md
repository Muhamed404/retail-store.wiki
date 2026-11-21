<sub>PAGE 2 OF 7</sub>

# The shop

> [!NOTE]
> **In one line:** the shop is 5 small apps. Each does one job and has its own storage.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/application-dark.svg">
  <img src="images/application.svg" alt="The shop" width="100%">
</picture>

| App | Its job | Its storage |
|---|---|---|
| **ui** | the website people see | none |
| **catalog** | the list of products | MySQL |
| **cart** | your basket | DynamoDB Local |
| **orders** | saves finished orders | Postgres + RabbitMQ |
| **checkout** | the steps to pay | Redis |

All five listen on port **8080**. Each one tells us if it is healthy (a *health* address) and shows numbers about itself (a *metrics* address). That is how we watch them.

**More:** [[All settings and addresses|Details-Services]]

---

| [[← The project|1-The-Project]] | [[Home]] | [[The machines →|3-The-Machines]] |
|:---|:---:|---:|
