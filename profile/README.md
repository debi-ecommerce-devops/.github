<div align="center">

# eCommerce Microservices Platform (DevOps Phase)

A polyglot-persistence **eCommerce Platform** built on **.NET 10** & **Vue 3**, composed of five decoupled services: a modern **Vue 3 Storefront**, an **Ocelot API Gateway** fronting **Users**, **Products**, and **Orders** microservices, communicating synchronously over HTTP with **Polly** resilience policies and asynchronously over **RabbitMQ** with **Redis** distributed caching.

![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet) ![Vue 3](https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vuedotjs) ![Vite](https://img.shields.io/badge/Vite-8.4-646CFF?logo=vite) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Users-336791?logo=postgresql) ![MySQL](https://img.shields.io/badge/MySQL-Products-4479A1?logo=mysql) ![MongoDB](https://img.shields.io/badge/MongoDB-Orders-47A248?logo=mongodb) ![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Events-FF6600?logo=rabbitmq) ![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker) ![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestrated-326CE5?logo=kubernetes)

</div>

---

## System Architecture

```mermaid
flowchart TB
    Client((Customer / Admin)) -->|HTTP / Ingress :80 / :443| ING[Kubernetes Ingress / Reverse Proxy]

    ING -->|/| FE[ecommerce-frontend<br/>Vue 3 + Vite + Nginx :80]
    ING -->|/gateway/* & /health| GW[API Gateway<br/>Ocelot + Polly QoS + Rate Limiting :8080]

    FE -.->|Client API Calls| GW

    GW -->|/gateway/Auth/* & /gateway/Users/*| U[Users API<br/>.NET 10 + Dapper :8080]
    GW -->|/gateway/products/*| P[Products API<br/>.NET 10 Minimal API + EF Core :8080]
    GW -->|/gateway/Orders/*| O[Orders API<br/>.NET 10 + Polly + Redis :8080]

    U --> UDB[(PostgreSQL 17<br/>eCommerceUsers)]
    P --> PDB[(MySQL 8.4<br/>eCommerceProducts)]
    O --> ODB[(MongoDB 7.0<br/>eCommerceOrders)]

    O <-->|Read-through cache + fallback| RC[(Redis 7)]
    O -->|Internal HTTP + Polly| U
    O -->|Internal HTTP + Polly| P

    P -->|Publish catalog update / delete events| MQ[(RabbitMQ 3<br/>product.exchange)]
    MQ -->|BackgroundService consumer| O

    style GW fill:#4c8bf5,color:#fff
    style FE fill:#42b883,color:#fff
```

## Service Catalog

| Repository | Service Role | Tech Stack | Internal Port | Exposed Port | Backing Infrastructure |
|---|---|---|---|---|---|
| 🛍️ [`ecommerce-frontend`](https://github.com/debi-ecommerce-devops/ecommerce-frontend) | Responsive Storefront, Catalog Studio & Order Management | Vue 3, Vite, Pinia, Nginx Alpine | `80` | `5173` | API Gateway (`5000`) |
| 🌐 [`api-gateway`](https://github.com/debi-ecommerce-devops/api-gateway) | Single public entry point, routing, rate limiting, caching, QoS | .NET 10, Ocelot 25, Polly | `8080` | `5000` | Users, Products, Orders APIs |
| 👤 [`users-api`](https://github.com/debi-ecommerce-devops/users-api) | User registration, authentication (JWT), and profile lookups | .NET 10, Web API, Dapper, FluentValidation | `8080` | `5001` | PostgreSQL (`5432`) |
| 📦 [`products-api`](https://github.com/debi-ecommerce-devops/products-api) | Product catalog CRUD & catalog change event publisher | .NET 10, Minimal API, EF Core, RabbitMQ | `8080` | `5002` | MySQL (`3306`), RabbitMQ (`5672`) |
| 🧾 [`orders-api`](https://github.com/debi-ecommerce-devops/orders-api) | Order management, cross-service aggregation, caching & event consumer | .NET 10, Web API, MongoDB.Driver, Redis, Polly, RabbitMQ | `8080` | `5003` | MongoDB (`27017`), Redis (`6379`), RabbitMQ (`5672`) |
| ⚙️ [`ecommerce-infra`](https://github.com/debi-ecommerce-devops/ecommerce-infra) | Cloud-native IaC, K8s manifests + HPA, Monitoring, Ansible, Nginx & Compose | Kubernetes, Terraform (AWS), Ansible, Prometheus, Grafana, Nginx | — | `80` / `3000` / `9090` | AWS EC2, RDS, S3, ALB |

---

## DEPI Project 4 — DevOps Deliverables Coverage

| # | Deliverable | Status & Artifacts |
|---|---|---|
| 1 | **Dockerized e-commerce microservices** | ✅ Multi-stage `Dockerfile` per service + `docker-compose.yml` |
| 2 | **CI/CD pipelines for updates** | ✅ GitHub Actions (`.github/workflows/ci-cd.yml` per microservice + Infrastructure GitHub Actions workflow) |
| 3 | **Kubernetes deployment with auto-scaling** | ✅ Kustomize `k8s/` manifests + `HorizontalPodAutoscaler` (`04-hpa.yaml`) |
| 4 | **Ansible server/configuration setup** | ✅ `ansible/site.yml` (Hardening, Docker, K3s, Nginx, Platform Deployment) |
| 5 | **Prometheus & Grafana monitoring** | ✅ `monitoring/` (Prometheus, Blackbox Exporter, cAdvisor, Redis Exporter, Grafana Dashboard) |
| 6 | **Nginx reverse proxy for routing** | ✅ Edge `nginx/nginx.conf` + Container `nginx.conf` + K8s NGINX Ingress |
| 7 | **Terraform for AWS EC2, RDS, S3, ELB** | ✅ `terraform/` (`vpc.tf`, `ec2.tf`, `rds.tf`, `s3.tf`, `elb.tf`) |
| 8 | **Automated rollback strategies** | ✅ Zero-downtime `RollingUpdate` + automatic `kubectl rollout undo` scripts & pipeline hooks |
| 9 | **Git repository for code and scripts** | ✅ [`github.com/debi-ecommerce-devops`](https://github.com/debi-ecommerce-devops) |

---

## DevOps & Deployment Guide

### 1. One-Click Local Development (Docker Compose)

Launch all 5 services, 4 databases, Redis cache, and RabbitMQ with seeded data:

```bash
# Clone the repository collection into your workspace
docker compose up --build -d
```

#### Access Endpoints:
- **Web Storefront:** [http://localhost:5173](http://localhost:5173)
- **API Gateway:** [http://localhost:5000](http://localhost:5000)
- **RabbitMQ Dashboard:** [http://localhost:15672](http://localhost:15672) (guest / guest)
- **Swagger Documentation:**
  - Users API: [http://localhost:5001/swagger](http://localhost:5001/swagger)
  - Products API: [http://localhost:5002/swagger](http://localhost:5002/swagger)
  - Orders API: [http://localhost:5003/swagger](http://localhost:5003/swagger)

---

### 2. Kubernetes Deployment (Minikube / Production K8s)

Deploy the entire decoupled architecture with declarative manifests and Kustomize:

```bash
# Start Minikube (if using local cluster)
minikube start

# Enable Ingress addon
minikube addons enable ingress

# Deploy all manifests to the 'ecommerce' namespace
kubectl apply -k k8s/

# Verify status of Pods, Services, and Deployments
kubectl get pods,svc,ingress -n ecommerce
```

---

### 3. CI/CD Automation (GitHub Actions)

Each service repository contains its own independent `.github/workflows/ci-cd.yml` workflow:
- **Continuous Integration (CI):** Triggers on push and pull requests to `main` / `develop`, restores dependencies, builds in `Release` mode, and executes unit tests.
- **Continuous Delivery (CD):** Builds multi-stage Docker images and pushes versioned tags to GitHub Container Registry (`ghcr.io/debi-ecommerce-devops/<service-name>`).
