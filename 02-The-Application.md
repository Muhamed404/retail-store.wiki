<sub>ACT 1 · UNDERSTAND &nbsp;·&nbsp; CHAPTER 2 OF 13 &nbsp; ●●○○○○○○○○○○○</sub>

# 2. The application

> **In this chapter you will learn** the 5 services, what each one talks to, and where their health and metrics live.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/application-dark.svg">
  <img src="images/application.svg" alt="Services" width="100%">
</picture>

| Service | Language | Port | Health | Metrics | Depends on |
|---|---|---|---|---|---|
| ui | Java 21 Spring | 8080 | `/actuator/health` | `/actuator/prometheus` | catalog, cart, orders, checkout |
| catalog | Go 1.23 Gin | 8080 | `/health` | `/metrics` | MySQL |
| cart | Java 21 Spring | 8080 | `/actuator/health` | `/actuator/prometheus` | DynamoDB Local |
| orders | Java 21 Spring | 8080 | `/actuator/health` | `/actuator/prometheus` | Postgres, RabbitMQ |
| checkout | NestJS | 8080 | `/health` | `/metrics` | Redis, orders |

## Main environment variables
| Service | Variable | Example |
|---|---|---|
| ui | `RETAIL_UI_ENDPOINTS_CATALOG` / `_CARTS` / `_ORDERS` / `_CHECKOUT` | `http://catalog:8080` |
| ui | `RETAIL_UI_THEME` | `default` / `green` / `orange` / `teal` |
| catalog | `RETAIL_CATALOG_PERSISTENCE_PROVIDER`, `_ENDPOINT`, `_DB_NAME`, `_USER`, `_PASSWORD` | `mysql`, `catalog-db:3306` |
| cart | `RETAIL_CART_PERSISTENCE_PROVIDER`, `_DYNAMODB_ENDPOINT`, `_DYNAMODB_TABLE_NAME`, `_DYNAMODB_CREATE_TABLE` | `dynamodb`, `http://carts-db:8000` |
| orders | `RETAIL_ORDERS_PERSISTENCE_PROVIDER`, `_ENDPOINT`, `_NAME`, `_USERNAME`, `_PASSWORD` | `postgres`, `orders-db:5432` |
| orders | `RETAIL_ORDERS_MESSAGING_PROVIDER`, `_RABBITMQ_ADDRESSES`, `_USERNAME`, `_PASSWORD` | `rabbitmq`, `rabbitmq:5672` |
| checkout | `RETAIL_CHECKOUT_PERSISTENCE_PROVIDER`, `_REDIS_URL`, `RETAIL_CHECKOUT_ENDPOINTS_ORDERS` | `redis`, `redis://checkout-redis:6379` |

⚠️ The upstream README lists orders' provider as `RETAIL_CHECKOUT_...` – the correct name is `RETAIL_ORDERS_PERSISTENCE_PROVIDER`.

Every service also has an in-memory mode (`*_PROVIDER=in-memory`) – handy for testing an image alone.


> [!TIP]
> **Remember from this chapter**
> - ui is the only entry point; it calls the other four.
> - Each service owns its database.
> - All listen on 8080 and expose health + metrics.

---

| [[← 1. The big picture|01-The-Big-Picture]] | [[Home]] | [[3. The machines →|03-The-Machines]] |
|:---|:---:|---:|
