# Hi, I'm Abdulla Abdullayev 👋

**Java Backend Developer** · Baku, Azerbaijan · **Open to junior backend roles**

I build server-side applications with **Java 21 and Spring Boot**: REST APIs, secure authentication,
relational data modelling and event-driven microservices. Currently studying Java Backend Development
at **EVO Academy** and pursuing an M.Sc. in Control of Technical Systems at **ASOIU**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdulla-abdullayev-b4b092224/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdullaabdullayevofficial@gmail.com)

---

## 🚀 Featured projects

### [E-Commerce & Learning Platform — Microservices](https://github.com/abdullaabdullayev/e-commerce)
Multi-module Spring Boot / Spring Cloud backend: **8 services + a shared contract module** behind an API gateway.
- Eureka service discovery, Spring Cloud Gateway, OpenFeign between services
- JWT access + hashed refresh tokens, login rate limiting, role-based access
- **Transactional outbox + RabbitMQ** for reliable registration events, with DLQ replay
- Database-per-service: PostgreSQL (Flyway migrations) and MongoDB for the product catalog
- Stock reservation and checkout flow across catalog, inventory and order services
- One-command Docker Compose setup, GitHub Actions CI with Testcontainers

`Java 21` `Spring Boot 3` `Spring Cloud` `RabbitMQ` `PostgreSQL` `MongoDB` `Flyway` `Docker`

### [HireReady — AI Interview Preparation](https://github.com/abdullaabdullayev/HireReady)
Spring Boot REST API powering a Flutter mobile app: users practise interview questions and get
LLM-graded feedback.
- JWT auth with refresh tokens, practice sessions, answer evaluation through an LLM API
- Resume / document upload to Cloudflare R2 (S3-compatible) with text extraction
- Progress analytics: streaks, weekly activity, per-skill breakdown

`Java 21` `Spring Boot 3` `Spring Security` `PostgreSQL` `S3 / R2` `LLM integration` `Flutter`

### [Sudoku Web App](https://github.com/abdullaabdullayev/sudokum)
Spring Boot backend that generates and validates puzzles, with a vanilla JavaScript frontend.

`Java` `Spring Boot` `PostgreSQL` `JavaScript`

---

## 🛠️ Tech stack

| Area | Technologies |
|---|---|
| **Language** | Java 21 (OOP, Collections, Streams, Concurrency) |
| **Backend** | Spring Boot, Spring MVC, Spring Cloud (Eureka, Gateway, OpenFeign), REST API design, Bean Validation |
| **Security** | Spring Security, JWT (access + refresh tokens), BCrypt |
| **Data** | PostgreSQL, MongoDB, Spring Data JPA, Hibernate, Flyway |
| **Messaging** | RabbitMQ, transactional outbox pattern |
| **Testing** | JUnit 5, Mockito, Spring Boot Test |
| **Tools** | Git, Gradle, Maven, Docker, Docker Compose, Postman, IntelliJ IDEA, Linux |

**Principles:** SOLID, layered architecture, DTO pattern, database-per-service, centralized exception handling

---

## 📌 Currently

- Building and hardening the microservices platform above
- Studying Java Backend Development at **EVO Academy**
- Looking for a **Junior Java Backend Developer** position
