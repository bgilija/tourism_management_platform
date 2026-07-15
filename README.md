  # Tourism Management Platform

  Microservices-based tourism platform — accommodation, booking, finance & adventure management. Built with Java, Spring
  Boot, Spring Cloud, RabbitMQ, Docker, and Grafana observability stack.

  ## Architecture

  The system consists of 10 independent microservices communicating via REST (OpenFeign) and async events (RabbitMQ),
  fronted by a single API Gateway.

  | Service | Port | Description |
  |---------|------|-------------|
  | Config Service | 8888 | Centralized configuration server |
  | Discovery Service | 8761 | Service registry (Netflix Eureka) |
  | Gateway Service | 8083 | API Gateway & load balancer |
  | Auth Service | 8085 | Authentication & authorization |
  | Smestaj Service | 8081 | Accommodation units & reservations |
  | Odrzavanje Service | 8082 | Maintenance work orders |
  | Avanture Service | 8084 | Adventure activities & bookings |
  | Vodici Service | 8087 | Tour guide management |
  | Booking Service | 8084 | Reservation processing |
  | Finance Service | 8086 | Invoices, payments & transactions |

  ## Tech Stack

  - **Backend:** Java 21, Spring Boot 3.x, Spring Cloud 2023/2025
  - **Messaging:** RabbitMQ
  - **Database:** MySQL 8.0 (per-service schema)
  - **API Docs:** SpringDoc OpenAPI (Swagger)
  - **Resilience:** Resilience4j (circuit breaker, rate limiter, retry)
  - **Tracing:** OpenTelemetry + Zipkin
  - **Logging:** Loki + Logback
  - **Monitoring:** Grafana
  - **Containerization:** Docker & Docker Compose

  ## Prerequisites

  - Docker & Docker Compose
  - Java 21+
  - Maven

  ## Running the Project

  ### Docker Compose (recommended)

  ```bash
  # Build all images
  docker compose build

  # Start all services
  docker compose up

  # Build and start in one shot
  docker compose up --build

  # Run in background
  docker compose up -d

  # Stop everything
  docker compose down

  Access Points

  ┌─────────────────────┬───────────────────────────────────────┐
  │       Service       │                  URL                  │
  ├─────────────────────┼───────────────────────────────────────┤
  │ API Gateway         │ http://localhost:8083                 │
  ├─────────────────────┼───────────────────────────────────────┤
  │ Eureka Dashboard    │ http://localhost:8761                 │
  ├─────────────────────┼───────────────────────────────────────┤
  │ Grafana             │ http://localhost:3000                 │
  ├─────────────────────┼───────────────────────────────────────┤
  │ Zipkin              │ http://localhost:9411                 │
  ├─────────────────────┼───────────────────────────────────────┤
  │ RabbitMQ Management │ http://localhost:15672                │
  ├─────────────────────┼───────────────────────────────────────┤
  │ Swagger (Smestaj)   │ http://localhost:8081/swagger-ui.html │
  └─────────────────────┴───────────────────────────────────────┘

  Observability

  All services are instrumented with:
  - Distributed tracing via OpenTelemetry/Zipkin — trace requests across services
  - Log aggregation via Loki — centralized log storage
  - Grafana dashboards — metrics and log visualization

  Iskopiraš ovo u `README.md` u root folderu novog repoa.