# Hi, I'm Abdulla Abdullayev 👋

**Java Backend Developer** · Baku, Azerbaijan · **Open to junior backend roles**

I build server-side systems with **Java 21 and Spring Boot**: event-driven microservices, REST and SOAP APIs,
secure authentication and correct handling of money and concurrency. Currently studying Java Backend
Development at **EVO Academy** and pursuing an M.Sc. in Control of Technical Systems at **ASOIU**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdulla-abdullayev-b4b092224/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdullaabdullayevofficial@gmail.com)

---

## 🚀 Featured projects

### [Digital Bank — Core Banking Microservices](https://github.com/abdullaabdullayev/digital-bank)
A core-banking platform built stage by stage, each stage a reviewed pull request with tests and CI.
- Accounts with a **double-entry ledger**; money is never a `double`
- Money transfers as a **Kafka saga** with transactional outbox, idempotent consumers and dead-letter topics
- **Redis** for idempotency keys, caching, distributed locks and gateway rate limiting
- **Keycloak** OAuth2 / JWT behind Spring Cloud Gateway
- WSDL-first **SOAP** exchange-rate service with official CBAR rates and cross-currency transfers
- Observability: Prometheus metrics, OpenTelemetry tracing, Grafana dashboards

`Java 21` `Spring Boot 3.5` `Kafka` `Redis` `PostgreSQL` `Keycloak` `Spring WS` `Testcontainers` `Docker`

### [Ticket Booking — High-Concurrency Seat Sales](https://github.com/abdullaabdullayev/ticket-booking) · *in progress*
Reserved-seat sales built around one rule: when thousands of buyers click "buy" on the same seats at once,
**no seat is ever sold twice**.
- Seat holds with TTL; pessimistic, optimistic and atomic-update locking compared under load
- Multi-threaded concurrency tests that prove there is no oversell
- Planned: Redis Lua holds, Event Sourcing + CQRS seat map over WebSocket, virtual waiting room,
  Resilience4j, sharding, and **k6** load tests with 10 000 concurrent buyers

`Java 21` `Spring Boot 3.5` `PostgreSQL` `Redis` `Kafka` `Resilience4j` `k6`

### [E-Commerce & Learning Platform — Microservices](https://github.com/abdullaabdullayev/e-commerce)
Spring Boot / Spring Cloud backend: **8 services + a shared contract module** behind an API gateway.
- Eureka discovery, Spring Cloud Gateway, OpenFeign between services
- JWT access + hashed refresh tokens, login rate limiting, role-based access
- **Transactional outbox + RabbitMQ** with DLQ replay; stock reservation and checkout flow
- Database-per-service: PostgreSQL (Flyway) and MongoDB for the product catalog

`Java 21` `Spring Boot 3` `Spring Cloud` `RabbitMQ` `PostgreSQL` `MongoDB` `Docker`

### [HireReady — AI Interview Preparation](https://github.com/abdullaabdullayev/HireReady)
Spring Boot REST API powering a Flutter mobile app: users practise interview questions and get LLM-graded feedback.
- JWT auth with refresh tokens, practice sessions, answer evaluation through an LLM API
- Resume upload to Cloudflare R2 (S3-compatible) with text extraction; progress analytics

`Java 21` `Spring Boot 3` `Spring Security` `PostgreSQL` `S3 / R2` `LLM` `Flutter`

<details>
<summary>More</summary>

- [Sudoku Web App](https://github.com/abdullaabdullayev/sudokum): Spring Boot backend that generates and validates puzzles, vanilla JavaScript frontend.

</details>

---

## 🛠️ Tech stack

| Area | Technologies |
|---|---|
| **Language** | Java 21 (OOP, Collections, Streams, Concurrency, virtual threads) |
| **Backend** | Spring Boot, Spring MVC, Spring Cloud (Gateway, Eureka, OpenFeign), Spring Web Services (SOAP), REST API design |
| **Security** | Spring Security, OAuth2 / Keycloak, JWT (access + refresh tokens), BCrypt |
| **Data** | PostgreSQL, MongoDB, Redis, Spring Data JPA, Hibernate, Flyway |
| **Messaging** | Apache Kafka, RabbitMQ, transactional outbox, saga pattern |
| **Testing** | JUnit 5, Mockito, AssertJ, Testcontainers, concurrency tests |
| **Observability** | Micrometer, Prometheus, OpenTelemetry, Grafana |
| **Tools** | Git, GitHub Actions, Gradle, Maven, Docker, Docker Compose, Postman, IntelliJ IDEA, Linux |

**Principles:** SOLID, layered architecture, database-per-service, idempotency, centralized error handling (RFC 7807)

---

## 📌 Currently

- Finishing **Digital Bank** (Kubernetes deployment next) and building **Ticket Booking**
- Studying Java Backend Development at **EVO Academy**
- Looking for a **Junior Java Backend Developer** position
