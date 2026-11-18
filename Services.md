# Services (the app)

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
