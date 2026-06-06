# Ecommerce Demo — Microservices Technical Specification

---

## Target

Build a simple e-commerce system with core business flows:

**Browse → Cart → Order → Payment (mock)**

---

## Core Domain

1. Identity (Auth)
2. Product Catalog
3. Cart
4. Order
5. Payment

---

## Service List

```
[API Gateway]
1. Auth Service
2. User Service
3. Product Service
4. Cart Service
5. Order Service
6. Payment Service
```

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Java 25 |
| Framework | Spring Boot 4.0.5 |
| Database | PostgreSQL 16 |
| Message Broker | Kafka (KRaft mode) |
| Container | Docker + Docker Compose |
| Build Tool | Maven |
| API Gateway | Kong API Gateway |
| Feign | Spring Cloud OpenFeign |

---

## 14. Generation Order

> Thứ tự generate để tránh missing dependencies.

### Service Order

```
1. Root parent pom.xml
2. docker-compose.yml + init-db.sql
3. auth-service         (no external service dependencies)
4. user-service         (no external service dependencies)
5. product-service      (no external service dependencies)
6. cart-service         (no external service dependencies)
7. order-service        (depends on: product-service Feign interface)
8. payment-service      
9. api-gateway          (routes to all services — configure last)
```

### Intra-Service File Order

```
a. domain/           (JPA entity classes)
b. repository/       (Spring Data Repository interfaces)
c. exception/        (BusinessException hierarchy + GlobalExceptionHandler)
d. dto/request/      (Request DTOs with @Valid annotations)
e. dto/response/     (Response DTOs)
f. event/            (Kafka event POJOs — if applicable)
g. client/           (Feign client interfaces — order-service only)
h. service/          (Service interface)
i. service/impl/     (Service implementation)
k. controller/       (REST controllers)
l. config/           (SecurityConfig, KafkaConfig, FeignConfig)
m. <Service>Application.java (main class)
n. src/main/resources/application.yml
p. Dockerfile
```
