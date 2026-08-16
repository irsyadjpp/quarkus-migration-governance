# Phase 4 — Validation & Release

Run these validation categories against the Phase 1 baseline, not against abstract "does it
compile" checks.

## Build validation
Clean build, compile, packaging, dependency resolution, static analysis — from a clean
environment.

## Unit testing
Cover business logic, validation, transformation, error handling, edge cases, important branches.
Prioritize business-critical components first.

## Integration testing
Database, Kafka, external API, SFTP, file storage, authentication, other services. Verify actual
integration behavior, not only mocks.

## Regression testing
Compare migrated behavior against the Phase 1 baseline: Input, Output, HTTP Status, Response
Body, Database State, Messages, External Calls, Errors, Transactions. Critical flows must not
regress.

## API contract validation
Endpoint, method, path, request/response structure, HTTP status, headers, validation, error
response. Any intentional breaking change must be documented and approved (not discovered later).

## Database validation
Schema, table mappings, SQL/native queries, transactions, isolation level, sequences, identity
generation, pagination, joins, lazy/eager loading, multi-datasource config, schema selection,
stored procedures. Extra care for multi-database/multi-schema systems.

## Transaction validation
Commit, rollback, propagation, isolation, nested operations, exception handling, async
processing. **Do not assume** a Spring transaction annotation swapped for Jakarta Transactions
produces identical behavior in every case — verify it.

## Messaging validation
Topic, producer, consumer, serialization/deserialization, acknowledgement, retry, dead-letter
behavior, ordering, partition behavior, offset handling, error handling.

## External integration validation
REST/SOAP, SFTP, file transfer, database integration, authentication, certificates, timeout,
retry, connection pooling.

## Security validation
Authentication, authorization, roles/permissions, token validation, OIDC, session behavior, TLS,
secrets, sensitive configuration.

## Performance validation
Before/after: startup time, memory, CPU, API latency, P95/P99 latency, throughput, DB query
count/latency, messaging throughput. A migration can be technically correct and still be an
unacceptable performance regression — don't skip this because functional tests passed.

## Observability validation
Application logs, structured logs, correlation ID, MDC, metrics, health checks, readiness,
liveness, tracing, error reporting.

## Test coverage
JaCoCo target: line coverage ≥ 90%, achieved through meaningful tests. Do not pad coverage with
tests that don't assert real behavior. Prioritize business logic, critical branches, error
handling, integration boundaries, transaction behavior. **Coverage is a quality indicator, not
proof of functional correctness (Rule 6).**

## Container validation
```
Application Build → Container Image → Container Startup → Health Check → Application Test
```
Validate Dockerfile/Containerfile, JVM options, env vars, configuration, secrets, filesystem
permissions, startup behavior.

## Kubernetes validation
Deployment, Service, ConfigMap, Secret, readiness/liveness/startup probes, resource
requests/limits, autoscaling, graceful shutdown. Must start and stay healthy in a
production-like environment.

## CI/CD validation
```
Source → Build → Test → Static Analysis → Security Scan → Package → Container Build → Deployment
```
The migration must not break the existing pipeline.

## Exit criteria for Phase 4

All of the above pass against the Phase 1 baseline, with no unexplained regression in latency,
memory, error rate, or security posture. If anything regresses, decide explicitly: accept with
documented rationale, or block release — don't let a regression pass silently because "the tests
are green."

For the full release checklist and report structure, see `governance-and-release.md`. For a
formal Testing/Performance/Security/Deployment section inside a TSD document, see
`document-generation/tsd-generation-prompt.md` sections 18–26.
