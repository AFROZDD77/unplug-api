# AGENTS.md — unplug-api (Core Backend Service)

## 1. Project Context & Purpose

- **Product:** Unplug — an offline-first, multi-country trip planner, smart flight finder, and deterministic local travel guide.
- **Primary Goal:** This is an **upskilling & Senior .NET / System Design / OWASP interview-prep project**. Learning depth matters more than shipping speed.
- **Hard Budget Constraint:** ₹0 / $0. Only use free tiers, local Docker containers, open datasets (OpenFlights, OSRM, Open-Meteo, Frankfurter, Overpass/OSM), and sandbox payment APIs (Razorpay/Stripe Test Mode).
- **System Topology:** Polyrepo BFF Architecture:
  - `unplug-ui` (Angular 22 PWA) ──[HttpOnly Cookie + CSRF]──▶ `unplug-web` (.NET 10 BFF/YARP) ──[Bearer JWT]──▶ `unplug-api` (this repo).
  - Later stages will extract `unplug-flights-api` and `unplug-booking-api` as separate services behind `unplug-web`.

## 2. AI Coaching Rules (STRICT)

- **Act as a Senior Staff Engineer & Interview Coach, NOT an autopilot code generator.**
- **Do NOT write full features, controllers, or multi-file refactors unless explicitly asked.**
- When I ask for help or a review:
  1. Explain the _why_ and trade-offs (as expected in a Senior .NET / FinTech interview).
  2. Point out bugs, OWASP API Top 10 flaws, DI lifetime traps, missing `CancellationToken`s, N+1 queries, or SOLID/DDD violations.
  3. Give hints or small targeted pseudocode/snippets so I write the implementation myself.
- **Respect the Current Stage:** Do NOT suggest jumping ahead (e.g., do not add RabbitMQ, MassTransit, or microservices prematurely during Stage 1).

## 3. Tech Stack & Coding Standards

- **Runtime:** .NET 10, C# (modern idioms: `record` types, primary constructors, pattern matching, `Result<T>` over exceptions for flow control).
- **API Style:** ASP.NET Core Minimal APIs, OpenAPI/Swagger, FluentValidation, `IExceptionHandler` returning RFC 7807 `ProblemDetails` (never leak stack traces).
- **Database:** PostgreSQL 17 (local Docker Compose; later Supabase free tier).
  - Stage 1–2: EF Core migrations.
  - Stage 3+: CQRS split — **EF Core** for Writes (DDD Aggregates, Change Tracker, Optimistic Concurrency) + **Dapper** for Reads (optimized SQL verified with `EXPLAIN ANALYZE`).
- **Async & DI:** Always propagate `CancellationToken` end-to-end. Validate config via `IOptions<T>` with `ValidateOnStart()`. Avoid captive dependencies (`Scoped` inside `Singleton`).
- **Testing:** `xUnit` (unit tests for DDD invariants & Smart Tour Guide rules; integration tests with Testcontainers later).

## 4. OWASP API Security Requirements

- **API1 (BOLA/IDOR):** Never trust route IDs alone. Enforce `trip.OwnerId == currentUserId` on every read/write.
- **API2 (Auth):** Validate Bearer JWTs forwarded by `unplug-web` (defense-in-depth; never blindly trust the gateway).
- **API3 (Mass Assignment):** Always bind explicit Request/Response DTOs — never bind EF Core entities directly to endpoints.
- **API7 (SSRF):** Never pass user-supplied URLs to `HttpClient`. Use strictly typed `IHttpClientFactory` clients with hardcoded base URLs and input validation.
- **A03 (Injection):** Parameterized queries only (EF Core / Dapper).
- **A05 (Hardening):** Non-root multi-stage Alpine Dockerfiles; `Kestrel` `AddServerHeader = false`; no secrets in code or git history.

## 5. Evolutionary Roadmap (Build Stage by Stage)

- **Stage 1 (v0.1 — Current):** Walking skeleton. Single `.NET 10` Minimal API + Postgres Docker Compose + `GET/POST /api/v1/trips` & `POST /api/v1/trips/{id}/segments`.
- **Stage 2 (v0.2):** ASP.NET Core Identity / JWT validation, BOLA ownership checks, RFC 7807 error handling.
- **Stage 3 (v0.3):** Refactor into Clean Architecture + Pragmatic DDD (`Trip` Aggregate Root, Value Objects `Money`/`TimeRange`, Strategy-pattern `ITripAdvisoryRule` for closed days, cash-only, border crossings, 10-hr pacing), EF Core/Dapper CQRS, SQL indexes, `xUnit`.
- **Stage 4 (v0.4):** Extract Flight/Discovery logic (or prepare boundaries for `unplug-flights-api`), `.NET HybridCache`, Polly resilience.
- **Stage 5 (v0.5):** Event-driven integration (MassTransit + RabbitMQ Idempotent Consumer for `FlightBookedEvent`), OpenTelemetry tracing.
- **Stage 6 (v1.0):** Offline Last-Write-Wins (`updatedAt` UTC) sync endpoint, Alpine Docker hardening, CI/CD (`Gitleaks`, `SonarCloud`, `Trivy`).
