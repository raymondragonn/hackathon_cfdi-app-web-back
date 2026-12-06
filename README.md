# Hackathon Invoicing API

Spring Boot back end built during a hackathon. It provides user registration and JWT authentication, data models for an invoicing domain, and an endpoint that stamps Mexican electronic invoices (CFDI) through the SW sapien test environment.

**Category:** Personal · Hackathon project
**Status:** Prototype
**Stack:** Java 17 · Spring Boot 3.4 · Spring Data JPA · MariaDB · JWT (jjwt) · BCrypt · SW sapien SDK · Maven

## Features

- `POST /register`: user registration with BCrypt-hashed passwords
- `POST /generate-token` and `POST /validate-token`: JWT login (24-hour tokens) and validation
- `GET /get-fruit`: sample endpoint protected by a Bearer token
- `POST /api/crearFactura`: receives CFDI XML and stamps it with the SW sapien API (test environment), returning UUID, seals and QR code
- JPA models for clients, branches, orders, products/services, taxes, payment methods and invoices

## Getting started

Requirements: JDK 17 and a MariaDB server.

Set the database URL in `src/main/resources/application.properties` (`spring.datasource.url`) and these environment variables: `DB_USERNAME`, `DB_PASSWORD` (MariaDB) and `SW_USER`, `SW_PASSWORD` (SW sapien account). The app runs on port 5050 and Hibernate creates or updates the tables on startup.

```bash
./mvnw spring-boot:run
```

## Credits

Team project. Original repository: [Scurvybelt/BackSpringHackathon](https://github.com/Scurvybelt/BackSpringHackathon).
