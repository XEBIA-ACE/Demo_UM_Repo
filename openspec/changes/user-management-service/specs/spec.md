# User Management Service — Detailed Specification

## Purpose

The User Management Service provides secure, reliable, and compliant user identity and profile management functionality for the Medication Management System. It authenticates users, manages profile and access data, and enforces permissions, supporting multiple user types (patients, providers, emergency responders, admin).

---

### Technology and Runtime Stack

- Primary Language: Java (Spring Boot)
- Database: PostgreSQL (encrypted at rest, strong consistency)
- Session Cache: Redis
- Authentication: OAuth 2.0 (+ PKCE, OpenID Connect, SAML)
- API Gateway: Kong (routing, security)
- Deployed as container within AWS EKS environment
- Observability: Prometheus/Grafana (metrics), ELK stack (logging), Jaeger (tracing)
- Compliance: HIPAA, GDPR, Swiss DPA, audit logging

---

## Requirements

### Requirement: Secure Authentication & Authorization

#### Scenarios

**Given** a user credential or OAuth authorization code  
**When** the user attempts to log in  
**Then** the system SHALL authenticate credentials via the configured IDP with OAuth 2.0 PKCE, supporting both internal credentials and external providers.

**Given** a user is authenticated  
**When** accessing protected endpoints  
**Then** the system SHALL enforce role-based access controls using the user’s assigned roles and permissions.

### Requirement: Profile Management

**Given** an authenticated user  
**When** creating, updating, or retrieving their profile  
**Then** the system SHALL process data via REST APIs, storing/retrieving information from the PostgreSQL user database.

**Data Model (User Profile):**  
- user_id (UUID, PK)
- email (string, unique, validated)
- hashed_password (string, internal only)
- roles (array<string>)
- name (string)
- contact_info (object)  
- emergency_contacts (array<object>)
- accessibility_preferences (object)
- language (enum: de, fr, it, en)
- notification_preferences (object)
- created_at, updated_at (timestamps)
- audit_fields

_Invariants such as required fields and email format are enforced at input validation._

### Requirement: Session Management

**Given** a successfully authenticated user  
**When** a session is established  
**Then** the system SHALL issue and cache a JWT and store live session in Redis, with idle and absolute timeouts.

### Requirement: Audit Logging & Compliance

- All authentication, authorization, and profile modification events SHALL be recorded in an immutable audit log.
- Audit log entries SHALL include user ID, event, timestamp, and source IP/address.

### APIs & Endpoints

The following (inferred from C3/C2 and LLD context):

- POST /auth/login — User login (OAuth 2.0 code/token flow; PKCE)
- POST /auth/logout — End session/invalidate token/cache
- POST /users — Create new user profile/account
- GET /users/{userId} — Retrieve profile, role, and preferences
- PUT /users/{userId} — Update profile or preferences
- GET /users/me — Get current authenticated user profile
- GET /sessions/me — Retrieve active session info
- DELETE /sessions/me — End session

**All endpoints are protected by API Gateway and require valid JWT or OAuth token (except login).**

**Inputs/Outputs:**  
Inputs are JSON requests as per OpenAPI conventions; outputs are user or session objects, JWT tokens, or error responses.

### Error Handling

- HTTP 4xx for validation/auth errors, 5xx for server/connectivity issues
- Standard error response model (code, message, details)
- Rate limits enforced and circuit breakers for Redis/Postgres outages

### Integration Points

- **Redis**: User sessions (connection, eviction on logout/timeout, resilience via retry and circuit breaker)
- **PostgreSQL**: User CRUD (transaction consistency, unique constraint on email, encryption)
- **Auth Providers**: HTTPS with OIDC/OAuth; failover to internal authentication if external IDP fails

### Key Flows

#### User Registration Flow (5–10 steps)
1. User submits registration data via POST /users.
2. Service validates input, checks uniqueness.
3. Entry is created in Postgres; password hashed (if internal).
4. Accessibility and notification preferences stored.
5. Audit entry created for registration.
6. Confirmation email is (optionally) sent by Notification Service (out of scope).

#### Login Flow
1. User initiates login via POST /auth/login.
2. OAuth2 code exchanged with IDP/provider.
3. User authenticated, roles loaded.
4. JWT issued, session cached in Redis.
5. Response contains token; session established.

#### Session End Flow
1. User requests logout (POST /auth/logout) or session expiry triggers deletion.
2. Session entry removed from Redis; JWT invalidated.

---

## Data Models

- **User**: as detailed above.
- **Session**: user_id, token, expiry.
- **Audit Log Entry**: user_id, event_type, timestamp, metadata.

---

## Interactions, Error, & Retry

- Use HTTP with appropriate error codes.
- Retries for Redis/Postgres failures per resilience patterns (exponential backoff, circuit breakers).
- All service-to-service calls (from API Gateway, internal requests) use SSL/TLS.

---

## TODO

- OpenAPI spec: precise schemas and security definitions (to be finalized).
- Related Feature IDs: add when features mapped.

---