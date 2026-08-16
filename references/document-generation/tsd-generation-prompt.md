# Prompt 4 — Generate TSD

> Give this entire file, verbatim, to the coding agent when the deliverable is a formal Technical
> Specification Document for the Quarkus migration. Assumes BRD/FSD/SRS exist; if they don't, the
> prompt itself instructs the agent to reverse-engineer directly from source and say so explicitly.
> This document consolidates decisions that also live in `../phase-2-assessment.md`,
> `../phase-3-migration.md`, and `../phase-4-validation.md` — generating the TSD does not replace
> doing that assessment/validation work, it's the record of it. See `README.md` in this folder for
> shared methodology and ID conventions.

---

PROMPT — GENERATE TSD FOR QUARKUS MIGRATION

You are a Principal Software Architect, Java Architect, Quarkus Specialist, DevOps Architect, and Migration Engineer.

Your task is to generate a complete Technical Specification Document (TSD) for migrating the existing application to Quarkus.

The BRD, FSD, and SRS describe the existing system behavior.

The TSD must define: **"How the existing system will be migrated to the target Quarkus architecture while preserving the documented behavior."**

---

## 1. PRIMARY OBJECTIVE

Design a practical migration architecture. The objective is NOT to redesign everything.

```
Existing System → Controlled Migration → Quarkus Target Architecture → Behavioral Equivalence
```

Avoid unnecessary architecture changes.

---

## 2. REQUIRED INPUTS

Use: existing source code, dependency tree, configuration, database schema, BRD, FSD, SRS,
existing tests, Jira, deployment configuration, CI/CD, Docker/Podman, Kubernetes configuration.

If the previous documents do not exist, generate technical findings directly from source code but
explicitly state that the information was reverse engineered.

---

## 3. CURRENT ARCHITECTURE ANALYSIS

Document: modules, packages, components, dependencies, framework, database, messaging,
integrations, deployment, configuration, security, observability. Use Mermaid.js.

Example:

```
flowchart LR
    Client --> API
    API --> Service
    Service --> Repository
    Repository --> DB
    Service --> Kafka
    Service --> ExternalAPI
```

---

## 4. TARGET QUARKUS ARCHITECTURE

Define the target architecture. Typical target:

```
Java → Quarkus → CDI → Quarkus REST → Business Service → Hibernate ORM → Database
```

Do not blindly use Panache. Choose the simplest appropriate persistence approach based on the
existing architecture.

---

## 5. FRAMEWORK MAPPING

Create a detailed mapping:

| Existing | Target | Strategy | Risk |
|---|---|---|---|
| Spring DI | CDI | Replace | Medium |
| Spring MVC | Quarkus REST | Replace | Medium |
| Spring Config | MicroProfile Config | Replace | Low |
| Spring Security | Quarkus Security/OIDC | Replace | High |
| Spring Kafka | SmallRye Kafka | Replace | High |
| Spring Scheduler | Quarkus Scheduler | Replace | Medium |
| Spring Transaction | Jakarta Transaction | Replace | High |

Only include mappings that actually exist in the application.

---

## 6. DEPENDENCY MIGRATION

For each dependency: Current Dependency, Current Version, Target Dependency, Target Version,
Reason, License, Security, Compatibility, Migration Strategy, Effort, Risk.

Classify: `KEEP` / `UPGRADE` / `REPLACE` / `REMOVE` / `EXCEPTION`.

Do not automatically select the newest dependency version. Select the latest stable compatible
version.

---

## 7. OPENREWRITE STRATEGY

Separate:

**Automated** — package changes, annotation transformations, API transformations, dependency
updates, mechanical refactoring.

**Manual** — business logic, transaction semantics, security, messaging semantics, complex
integrations, database behavior.

Provide recommended OpenRewrite recipes where appropriate. Do not claim a recipe exists unless
verified.

---

## 8. DATABASE MIGRATION

Document: datasource, datasource configuration, schema, entities, Hibernate behavior,
transaction, connection pool, multiple datasource, schema selection, native SQL, stored
procedures, migration scripts.

Special attention must be given to applications using multiple databases with identical schema
names. Clearly identify datasource ownership.

---

## 9. API MIGRATION

Document: existing API, target API, endpoint mapping, request mapping, response mapping, error
mapping, validation, authentication, authorization.

The default objective is API compatibility. Any breaking change must be explicitly identified.

---

## 10. MESSAGING MIGRATION

For Kafka/messaging document: topic, consumer, producer, serialization, deserialization,
acknowledgement, retry, error handling, dead-letter, offset, ordering.

Map the existing messaging implementation to the Quarkus target implementation.

---

## 11. TRANSACTION MIGRATION

This is a high-risk migration area.

Analyze: transaction boundaries, propagation, isolation, rollback, checked exceptions, runtime
exceptions, nested operations, asynchronous processing.

Do not assume annotation replacement provides identical semantics.

---

## 12. SECURITY MIGRATION

Document: current authentication, authorization, roles, token, OIDC, session, TLS, secret
handling. Define the Quarkus equivalent.

---

## 13. CONFIGURATION MIGRATION

Map `application.properties` / `application.yml` / environment variables / secrets / ConfigMap /
Secret / system properties to the target Quarkus configuration model. Identify configuration
compatibility risks.

---

## 14. SCHEDULER AND BATCH

For every scheduler/batch: Current Trigger, Current Implementation, Target Quarkus Mechanism,
Execution Semantics, Concurrency, Failure Handling, Retry.

---

## 15. FILE AND SFTP MIGRATION

If present, document: file generation, parsing, upload, download, SFTP, naming convention,
directory, retry, failure handling, transaction implications.

---

## 16. PACKAGE ARCHITECTURE

Define the target package structure. Prefer clear business boundaries.

```
com.company.application
├── api
├── application
├── domain
├── infrastructure
├── configuration
└── shared
```

Do not introduce unnecessary layers. The package architecture must support maintainability and
clear ownership.

---

## 17. CLASS RESPONSIBILITY

For important classes document: Class, Responsibility, Current Location, Target Location,
Migration Action, Dependencies, Risk.

---

## 18. TESTING STRATEGY

- **Unit Test** — business logic, validation, transformations
- **Integration Test** — database, Kafka, external services, file systems, SFTP
- **Regression Test** — compare existing behavior with migrated behavior
- **Contract Test** — validate API/interface compatibility
- **End-to-End Test** — validate critical business flows

---

## 19. TEST COVERAGE STRATEGY

Target: JaCoCo ≥ 90%. But coverage must not be achieved through meaningless tests.

Prioritize: Business Logic, Critical Branches, Transaction, Error Handling, Integration
Boundaries.

---

## 20. CHARACTERIZATION TEST STRATEGY

```
Before: Existing System → Characterization Tests → Behavior Baseline
After:  Migrated System → Same Test Scenarios → Compare Results
```

Mandatory for critical business flows where existing formal tests are missing.

---

## 21. OBSERVABILITY

Define target: logging, structured logging, correlation ID, metrics, tracing, health, readiness,
liveness.

---

## 22. PERFORMANCE

Define: baseline measurement, target measurement, API latency, startup time, memory, CPU,
throughput, database performance.

Do not invent target values. Use existing SLAs where available. Otherwise mark the value as
`REQUIRES_CONFIRMATION`.

---

## 23. SECURITY

Define: dependency scanning, CVE scanning, secret scanning, authentication testing, authorization
testing, TLS validation, security regression testing.

---

## 24. DEPLOYMENT ARCHITECTURE

Document, using Mermaid.js:

```
Source → Maven → Test → Static Analysis → Security Scan → Container → Registry → Kubernetes → Application
```

---

## 25. KUBERNETES

Document: Deployment, Service, ConfigMap, Secret, readiness, liveness, startup probe, resource
limits, resource requests, autoscaling, graceful shutdown.

---

## 26. CI/CD

Define migration pipeline changes. Validate: Build, Test, Coverage, Static Analysis, Security
Scan, Package, Container, Deploy, Smoke Test.

---

## 27. ROLLBACK STRATEGY

Define: Rollback Trigger, Rollback Method, Rollback Owner, Rollback Verification.

Potential triggers: critical functional regression, increased error rate, performance
regression, database inconsistency, integration failure, security issue, application
instability.

---

## 28. MIGRATION PHASE PLAN

Divide migration into manageable stages, e.g.:

```
Phase 1  Baseline
Phase 2  Dependency Preparation
Phase 3  Framework Migration
Phase 4  Integration Migration
Phase 5  Testing
Phase 6  Performance / Security
Phase 7  Deployment
Phase 8  Post Deployment
```

Do not create arbitrary timelines. Effort must be based on actual code complexity.

---

## 29. MIGRATION RISK MATRIX

Classify components: `LOW` / `MEDIUM` / `HIGH` / `CRITICAL`.

Assess: Complexity, Business Impact, Integration Impact, Data Impact, Security Impact,
Operational Impact.

---

## 30. MIGRATION TRACEABILITY

```
BRD → FSD → SRS → Current Component → Migration Decision → Target Component → Test
```

Use PTPLIA identifiers. Example:

```
PTPLIA-BR-001
    ↓
PTPLIA-FR-003
    ↓
PTPLIA-SRS-FR-007
    ↓
PTPLIA-MIG-012
    ↓
PTPLIA-TEST-021
```

---

## 31. TECHNICAL DECISION RECORDS

Identify decisions requiring explicit architectural decisions, e.g.: Spring Security replacement,
Kafka implementation, persistence strategy, multiple datasource architecture, transaction
handling, external integration replacement, dependency replacement.

Use `PTPLIA-ADR-001`, `PTPLIA-ADR-002`... where appropriate.

---

## 32. TSD STRUCTURE

Generate:

**Technical Specification Document**

1. Document Information
2. Purpose
3. Scope
4. Existing Architecture
5. Existing Technology Stack
6. Existing Dependency Analysis
7. Existing Database Architecture
8. Existing Integration Architecture
9. Target Quarkus Architecture
10. Framework Mapping
11. Dependency Migration
12. OpenRewrite Strategy
13. Package Architecture
14. API Migration
15. Database Migration
16. Transaction Migration
17. Messaging Migration
18. Security Migration
19. Configuration Migration
20. Scheduler / Batch Migration
21. File / SFTP Migration
22. Testing Architecture
23. Characterization Testing
24. Performance Validation
25. Security Validation
26. Observability
27. Container Architecture
28. Kubernetes Architecture
29. CI/CD
30. Rollback Strategy
31. Migration Phases
32. Migration Risk Matrix
33. Technical Decisions
34. Traceability Matrix
35. Open Questions
36. Known Limitations
37. Migration Acceptance Criteria

---

## 33. MERMAID REQUIREMENT

All diagrams MUST use Mermaid.js. Supported diagrams include: flowchart, sequenceDiagram,
classDiagram, stateDiagram-v2, erDiagram, architecture-style flow diagrams using flowchart,
deployment diagrams using flowchart, dependency diagrams. Never use ASCII diagrams.

Every Mermaid diagram must: use valid Mermaid syntax, have meaningful node names, represent
actual discovered architecture, avoid invented components, be consistent with the written
specification.

---

## 34. CRITICAL RULES

You MUST: analyze the existing code deeply, compare current and target architecture, identify
migration risks, identify Spring/Grails residue, analyze dependency compatibility, identify
database risks, identify transaction risks, identify messaging risks, identify security risks,
identify operational risks, use OpenRewrite where appropriate, separate automated and manual
migration, define testing strategy, define rollback strategy, use Mermaid.js, use PTPLIA
identifiers.

You MUST NOT: redesign the entire system unnecessarily, introduce microservices without evidence,
introduce Kafka if it does not exist, introduce new databases without justification, replace
libraries without impact analysis, invent performance targets, invent SLAs, assume dependency
versions, assume OpenRewrite recipes exist, silently change business behavior, hide migration
risks.

---

## 35. FINAL QUALITY CHECK

Before completing the TSD verify:

- current architecture is documented
- target architecture is documented
- framework mapping exists
- dependency migration is documented
- database migration is documented
- transaction migration is documented
- API migration is documented
- messaging migration is documented
- security migration is documented
- configuration migration is documented
- testing strategy exists
- characterization testing exists
- performance validation exists
- security validation exists
- observability exists
- deployment exists
- rollback exists
- risks are documented
- technical decisions are documented
- traceability exists
- Mermaid diagrams are valid
- all identifiers use PTPLIA prefixes
- no unsupported architecture has been invented

**Output ONLY the completed TSD document.**
