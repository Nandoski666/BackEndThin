# Thin Wallet Constitution

## Core Principles

### I. Domain-Driven Architecture
Every feature must follow domain-driven design principles. Code MUST be organized by domain (user, transaction, circle, etc.) not by technical layer. Services MUST encapsulate business logic; repositories MUST only handle data access. Entities MUST represent domain concepts with clear boundaries.

### II. API-First Design
Every library MUST expose functionality via RESTful APIs. Endpoints MUST use `/api/v1` versioning. All requests MUST be validated with `@Valid` and `@Validated`. All responses MUST use the `ApiResponse<T>` wrapper pattern for consistency.

### III. Test-First Development (NON-NEGOTIABLE)
TDD is mandatory for all services: tests written → user approved → tests fail → then implement. Red-Green-Refactor cycle MUST be strictly enforced. Unit tests REQUIRED for all services; integration tests REQUIRED for all controllers.

### IV. Security-First
All endpoints MUST be protected with appropriate authorization. JWT tokens REQUIRED for stateless authentication. Roles and scopes MUST be validated on sensitive operations. Sensitive data (passwords, tokens) MUST NEVER be logged.

### V. Observability
All services MUST use structured logging with Lombok's `@Slf4j`. Business operations MUST use `log.info()`, development details use `log.debug()`. Correlation IDs REQUIRED for request tracing. Performance metrics REQUIRED for critical operations.

## Technology Standards

This project uses Java 17+ with Spring Boot and Maven. All code MUST follow the structure defined in AGENTS.md.

- **Language**: Java 17+
- **Build Tool**: Maven (./mvnw)
- **Framework**: Spring Boot
- **Database**: JPA with soft delete patterns
- **Validation**: Jakarta Bean Validation

**Linting**: All PRs MUST pass `./mvnw checkstyle:check` before merge.

## Development Workflow

All features MUST follow the .specify workflow:
1. Create feature branch from main
2. Use /speckit.specify to create feature specification
3. Use /speckit.plan to create implementation plan
4. Use /speckit.tasks to generate task list
5. Implement with TDD approach
6. All tests MUST pass `./mvnw test`
7. Full verification via `./mvnw verify`

**Code Review**: All changes require pull request with review. Complexity MUST be justified in PR description.

## Governance

This constitution supersedes all other practices. Amendments require:
1. Documentation of changes
2. Approval via PR
3. Version bump following semantic versioning

All PRs/reviews MUST verify compliance with these principles. Use AGENTS.md for runtime development guidance.

**Version**: 1.0.0 | **Ratified**: 2026-03-24 | **Last Amended**: 2026-03-24