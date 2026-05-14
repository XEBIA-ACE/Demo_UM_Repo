# User Management Service — Technical Design

## Architecture Approach

- Implemented as a Spring Boot (Java) microservice within a Kubernetes (EKS) cluster.
- Exposes RESTful APIs via Kong API Gateway for authentication, user, and session management.
- Relies on PostgreSQL (encrypted) for user data, Redis for session caching, and integrates with external OAuth 2.0 identity providers.
- Stateless design — relies solely on Redis for session state.

## Data Flow

1. **Authentication**
   - User requests (login, token refresh) received by API Gateway; routed to User Management Service.
   - Authentication is delegated to OAuth 2.0 provider (with PKCE), or internal credential check.
   - Upon success, JWT token is created and cached in Redis.

2. **Profile Management**
   - All user-related CRUD operations use HTTPS via API Gateway.
   - Profile data is read from/written to PostgreSQL.
   - Email, roles, emergency contacts, accessibility, and notification preferences stored per user.

3. **Session Handling**
   - JWT tokens represent user sessions.
   - Redis manages session lifecycle and evicts expired entries.
   - Logout or session timeout leads to cache invalidation.

4. **Audit Logging**
   - Each authentication or profile change event is published to the logging system (ELK stack).
   - All audit-critical data is appended to the audit log (tamper-evident storage).

## API Overview

- POST /auth/login — Login via OAuth (OAuth 2.0 Code, OIDC, internal support)
- POST /auth/logout — Session/token invalidation
- POST /users — New user registration
- GET /users/{userId} — Profile retrieval
- PUT /users/{userId} — Profile update
- GET /users/me — Self profile
- GET /sessions/me — Session status
- DELETE /sessions/me — Session end

## Key Design Decisions

- **Separation of Concerns:** All authentication/profile code isolated from medication or notification logic.
- **Resilience:** Redis/DB access wrapped in circuit breakers and retry patterns.
- **Security:** Full end-to-end encryption, minimum password/entropy requirements, all tokens time-limited and refreshable.
- **Observability:** All metrics logged via Prometheus; key events traced with Jaeger.

## Integration & Dependencies

- **API Gateway (Kong):** Request routing, authz, and rate limiting.
- **PostgreSQL:** Direct JDBC connection for user record CRUD.
- **Redis:** Direct client for session caching.
- **OAuth Providers:** Secure HTTP/OIDC channel, automatic provider failover.
- **Audit Logging:** Logging framework direct to ELK stack.

## Files and Modules

- UserController
- AuthController
- SessionController
- UserService (business logic)
- UserRepository (JPA/Postgres)
- RedisSessionManager
- OAuth2Client
- AuditLogger
- SecurityConfig (roles, permissions, JWT, CORS)
- DTOs: UserCreate, UserUpdate, UserProfile, LoginRequest/Response

## Containerization & Deployment

- Dockerized; runs in EKS as 3 pods; rolling updates managed by ArgoCD.
- Monitored by Prometheus, logs to ELK, traced by Jaeger.
- Metrics exposed via /actuator/prometheus endpoint.

## TODOs

- Finalize OpenAPI details and security definitions.
- Add Feature IDs mapping to endpoints where available.

---