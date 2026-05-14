# User Management Service – Technical Implementation Plan

## Architecture

- **Language/Framework**: Java, Spring Boot, JPA
- **Deployment**: Docker container on AWS EKS; 3 replicas minimum
- **API Ingress**: Kong API Gateway (HTTPS, JWT protected)
- **Database**: PostgreSQL via RDS, encrypted, accessed with JPA/Hibernate
- **Cache**: Redis (ElastiCache) for session/token cache, rate limiting
- **Authentication**: OAuth 2.0 (PKCE), OIDC, plus local (optional), with external IDP fallback support
- **Observability**: Prometheus (metrics), ELK (logs), Jaeger (tracing)

## Core Components

- **Controllers**:
    - AuthController: Handles login/logout, session token issuance/revocation
    - UserController: CRUD user profile, preferences, emergency contacts
    - SessionController: Self-service endpoints for session lookup/revocation
- **Services**:
    - UserService: Registration, profile management
    - AuthService: OAuth logic, token validation, role mapping
    - SessionService: JWT generation/validation, Redis storage
    - AuditService: Emits events to centralized audit log
- **Repositories (DAO):**
    - UserRepository (Postgres via JPA)
    - AuditLogRepository

## Data Models

- `User`: user_id (UUID, PK), email, hashed_password (if local), roles, full_name, contact_info, emergency_contacts, accessibility_preferences, language, notification_preferences, created_at, updated_at
- `Session`: session_id (token), user_id, ttl, issued_at, expires_at
- `AuditLog`: audit_id, user_id, action, timestamp, details

## Integrations

- **API Gateway**: All requests routed and authenticated via Kong
- **Postgres**: Strong consistency, backup/restore procedures, encryption at rest
- **Redis**: Ephemeral session and token cache; invalidate on change or logout
- **OAuth Providers**: Secure HTTP, automatic fallback, OIDC claims mapping
- **Compliance Systems**: Expose audit and access logs for inspection

## API Endpoints

- POST `/auth/login`
- POST `/auth/logout`
- POST `/users` (register)
- GET `/users/{id}|/me`
- PUT `/users/{id}|/me`
- GET `/sessions/me`
- DELETE `/sessions/me`

## Security & Compliance

- TLS 1.3 for every endpoint
- JWT with signed, encrypted, short-lived access/refresh tokens
- MFA flow via external IDP optional per configuration
- Endpoint-level RBAC annotation/enforcement in code
- All audit events non-repudiable and tamper-evident

## Deployment Steps

1. Build Docker image; push to registry
2. Helm chart or K8s manifest per environment (EKS)
3. Integrate with Kong using OpenAPI spec for route and security config
4. Verify DB schema (Liquibase/Flyway migration and audit triggers)
5. Configure Redis DNS/credentials; session TTL parameters
6. Deploy Prometheus/Grafana dashboards and log aggregation for service
7. Enable and test OpenTelemetry traces through controllers/services

## TODO / Unresolved

- OpenAPI schemas/specs to be finalized
- Mapping of Feature/Capability IDs to endpoints
- Full end-to-end and load testing plan

---