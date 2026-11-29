<div align="center">

# eCommerce Microservices Platform

A polyglot-persistence **eCommerce Backend Platform** built on **.NET 10**, composed of four decoupled services: an **Ocelot API Gateway** fronting **Users**, **Products**, and **Orders** microservices, communicating synchronously over HTTP with **Polly** resilience policies and asynchronously over **RabbitMQ** with **Redis** distributed caching.

![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Users-336791?logo=postgresql) ![MySQL](https://img.shields.io/badge/MySQL-Products-4479A1?logo=mysql) ![MongoDB](https://img.shields.io/badge/MongoDB-Orders-47A248?logo=mongodb) ![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Events-FF6600?logo=rabbitmq)

</div>

---

## System Architecture

```mermaid
flowchart TB
    Client((Client / Frontend / API Consumer)) -->|HTTP :5000| GW[API Gateway<br/>Ocelot + Polly QoS + Rate Limiting]

    GW -->|/gateway/Auth/* & /gateway/Users/*| U[Users API<br/>.NET 10 + Dapper]
    GW -->|/gateway/products/*| P[Products API<br/>.NET 10 Minimal API + EF Core]
    GW -->|/gateway/Orders/*| O[Orders API<br/>.NET 10 + Polly + Redis]

    U --> UDB[(PostgreSQL<br/>eCommerceUsers)]
    P --> PDB[(MySQL<br/>eCommerceProducts)]
    O --> ODB[(MongoDB<br/>eCommerceOrders)]

    O <-->|Read-through cache + fallback| RC[(Redis)]
    O -->|Internal HTTP + Polly| U
    O -->|Internal HTTP + Polly| P

    P -->|Publish update / delete events| MQ[(RabbitMQ<br/>product.exchange)]
    MQ -->|BackgroundService consumer| O

    style GW fill:#4c8bf5,color:#fff
```

## Service Catalog

| Repository | Service Role | Tech Stack | Default Local Port | Backing Infrastructure |
|---|---|---|---|---|
| 🌐 [`api-gateway`](https://github.com/debi-ecommerce-devops/api-gateway) | Single public entry point, routing, rate limiting, caching, QoS | .NET 10, Ocelot, Polly | `5000` | Users, Products, Orders APIs |
| 👤 [`users-api`](https://github.com/debi-ecommerce-devops/users-api) | User registration, authentication, and profile lookups | .NET 10, Web API, Dapper, FluentValidation, AutoMapper | `8000` | PostgreSQL (`5432`) |
| 📦 [`products-api`](https://github.com/debi-ecommerce-devops/products-api) | Product catalog CRUD & catalog change event publisher | .NET 10, Minimal API, EF Core, RabbitMQ.Client, FluentValidation | `9000` | MySQL (`3306`), RabbitMQ (`5672`) |
| 🧾 [`orders-api`](https://github.com/debi-ecommerce-devops/orders-api) | Order management, cross-service aggregation, caching & event consumer | .NET 10, Web API, MongoDB.Driver, Redis, Polly, RabbitMQ.Client | `7000` | MongoDB (`27017`), Redis (`6379`), RabbitMQ (`5672`) |

## Operational & Observability Readiness

Every service in this organization is standardized on **.NET 10 (`net10.0`)** and exposes consistent operational contracts:

- **Health Check Probes** (ready for load balancers and orchestrators):
  - `GET /health` — Aggregated health report (`200 OK` / `503 Service Unavailable`)
  - `GET /health/live` — Liveness probe (process health only)
  - `GET /health/ready` — Readiness probe (verifies live connectivity to the service's backing database)
- **OpenAPI / Swagger Documentation**:
  - Enabled automatically in `Development`, or in any environment by setting `SWAGGER_ENABLED=true` (`/swagger/v1/swagger.json` & `/swagger`).
- **Environment-Driven Configuration**:
  - Zero hardcoded hosts or secrets. Connection endpoints, downstream service hosts/ports, Redis, RabbitMQ, and Polly fault-tolerance thresholds are configurable via environment variables in both `Development` and `Production`.
- **Database Initialization & Seed Data**:
  - Each data-owning service includes idempotent schema/seed scripts under `database/` (`init-users-db.sql`, `init-products-db.sql`, `init-orders-db.js`) as well as optional startup schema verification (`Database:SeedSampleData`).
- **Automated Unit Test Suites**:
  - Every repository builds cleanly with `dotnet build` and ships automated tests runnable via `dotnet test` (xUnit, Moq, AutoFixture, FluentAssertions).

## Quick Local Verification

1. Ensure backing services are running locally (PostgreSQL on `5432`, MySQL on `3306`, MongoDB on `27017`, Redis on `6379`, RabbitMQ on `5672`).
2. Build and test any repository:
   ```bash
   dotnet restore
   dotnet build --no-restore
   dotnet test --no-build
   ```
3. Run each service in its repository:
   ```bash
   # Users API (:8000)
   dotnet run --project users-api/eCommerce.API --launch-profile http

   # Products API (:9000)
   dotnet run --project products-api/eCommerce.API --launch-profile http

   # Orders API (:7000)
   dotnet run --project orders-api/eCommerce.API --launch-profile http

   # API Gateway (:5000)
   dotnet run --project api-gateway/eCommerce.API.Gateway --launch-profile http
   ```
