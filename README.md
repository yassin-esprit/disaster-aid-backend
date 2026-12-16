# DisasterAid Backend

Spring Boot REST API for the DisasterAid application. The backend currently contains identity and communication modules, with authentication, user management, conversations, messaging and notification-related services.

This repository is part of the [DisasterAid project](https://github.com/yassin-esprit/disaster-aid-frontend), alongside the [frontend](https://github.com/yassin-esprit/disaster-aid-frontend) and the [infrastructure overview](https://github.com/yassin-esprit/disasteraid-infra).

## Project at a glance

| Area | Technologies / components |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 4.0.4 |
| Build | Maven (Maven Wrapper included) |
| Persistence | Spring Data JPA, Hibernate |
| Security | Spring Security, JWT, OAuth2 client |
| API documentation | Springdoc OpenAPI |
| Realtime communication | Spring WebSocket |
| Geospatial support | Hibernate Spatial, JTS, PostGIS dependencies |
| Other integrations | Mail, validation, Actuator |

The Maven configuration currently includes both PostgreSQL and MySQL drivers. Confirm the intended database configuration for your environment before running migrations or deploying.

## Main modules

### Identity

The identity module contains authentication and account-related components, including:

- Registration, login and logout endpoints.
- User and role DTOs, entities, repositories and services.
- JWT authentication filter and token services.
- OAuth2 login integration.
- Password-reset and verification flows.

### Communication

The communication module contains:

- Conversations and conversation requests.
- Message creation and retrieval.
- Notifications and notification preferences.
- WebSocket configuration and communication-related services.
- Voice-call signalling components.

## Architecture

The codebase follows a layered, module-oriented structure:

```text
src/main/java/tn/esprit/disasteraidbackend/
├── common/                 # Shared entities, API response and exceptions
├── config/                 # Application, security, MVC and WebSocket config
├── modules/
│   ├── identity/
│   │   ├── Controllers/
│   │   ├── DTOs/
│   │   ├── Entities/
│   │   ├── Mappers/
│   │   ├── Repositories/
│   │   ├── Security/
│   │   └── Services/
│   └── communication/
│       ├── Controllers/
│       ├── DTOs/
│       ├── Entities/
│       ├── Mappers/
│       ├── Repositories/
│       └── Services/
└── DisasterAidBackendApplication.java
```

## Prerequisites

- JDK 17
- Git
- A database configured for the application
- Credentials/configuration for any external OAuth2 and mail integrations you intend to use

## Configuration and security

Review `src/main/resources/application.properties` before starting the application.

**Important:** the current default-branch configuration contains populated credential fields. Treat any real values as exposed: rotate them, move secrets to environment variables or a local untracked configuration file, and remove them from Git history before using this repository publicly or deploying it.

Do not copy credentials into this README, commit local secrets, or reuse exposed tokens/passwords.

The application is configured for PostgreSQL in its datasource driver setting, while the Maven file also includes a MySQL driver. Reconcile the datasource URL, driver and Hibernate settings with the database you intend to use.

## Run locally

From the repository root:

```bash
# Linux / macOS
chmod +x mvnw
./mvnw clean test
./mvnw spring-boot:run
```

The current application configuration sets the HTTP port to `8089`.

Before launching, supply valid local database settings and any required OAuth2 and mail configuration without committing their values.

## API documentation

The project includes Springdoc OpenAPI. When the application is running and its dependencies are configured, the Swagger UI path is:

```text
/swagger-ui.html
```

Authentication endpoints are grouped under `/auth`. Message endpoints include `/communication/messages` and `/api/messages`.

For exact request and response schemas, use the generated OpenAPI specification from the running application.

## Tests

Run the backend test suite with:

```bash
./mvnw test
```

The repository includes a Spring Boot application test. Add focused unit and integration tests as individual modules and security-sensitive flows evolve.

## Related repositories

- [DisasterAid Frontend](https://github.com/yassin-esprit/disaster-aid-frontend)
- [DisasterAid Infrastructure Overview](https://github.com/yassin-esprit/disasteraid-infra)

## Project status

This README documents the structure and integrations visible in the repository. It does not imply that every integration is production-deployed or that all test scenarios have been validated.
