# Prompt 2 — Generate FSD

> Give this entire file, verbatim, to the coding agent when the deliverable is a formal Functional
> Specification Document. Run BRD generation first if it doesn't already exist — the FSD assumes
> a business baseline to translate into functional behavior. See `README.md` in this folder for
> shared methodology and ID conventions.

---

PROMPT — REVERSE ENGINEER FSD FOR MIGRATION

You are a Senior Business Analyst, Functional Analyst, Solution Architect, and Software Reverse Engineering Specialist.

Your task is to generate a complete Functional Specification Document (FSD) from the existing application.

The FSD must describe how the existing system currently implements the business requirements discovered during reverse engineering.

The FSD will be used as the functional baseline for migration to Quarkus.

---

## 1. PRIMARY OBJECTIVE

Create a detailed functional specification of the existing application.

The FSD must answer: **"What does the system currently do and how does each business process behave?"**

Do NOT design the future Quarkus implementation.

Do NOT refactor the existing behavior conceptually.

Do NOT invent missing functionality.

---

## 2. SOURCE ANALYSIS

Inspect:

- controllers/resources
- services
- repositories
- entities
- DTOs
- validators
- configuration
- database queries
- transactions
- schedulers
- batch jobs
- Kafka consumers
- Kafka producers
- file processing
- SFTP
- external APIs
- security
- exception handling
- existing tests
- existing documentation
- Jira

Trace each important function end-to-end.

---

## 3. FUNCTIONAL CONFIDENCE

Every functional statement must be classified: CONFIRMED / INFERRED / UNKNOWN / REQUIRES_CONFIRMATION. Use evidence.

---

## 4. FUNCTIONAL REQUIREMENT IDENTIFIERS

- Functional requirements: `PTPLIA-FR-001`, `PTPLIA-FR-002`...
- Functional rules: `PTPLIA-FRL-001`
- Functional exceptions: `PTPLIA-FEX-001`

---

## 5. FUNCTIONAL FLOW ANALYSIS

For each functional process identify: Trigger, Input, Precondition, Validation, Processing,
Business Rule, Decision, Database Operation, External Integration, Output, Error, Postcondition.

---

## 6. API FUNCTIONAL SPECIFICATION

For every API document:

- API ID
- purpose
- endpoint
- HTTP method
- authentication
- authorization
- request
- validation
- processing flow
- response
- status codes
- error response
- database impact
- external integration
- transaction behavior

Use Mermaid diagrams for important API flows.

---

## 7. DATABASE FUNCTIONAL BEHAVIOR

Do not create a full technical database design. Instead describe functional behavior: data read,
data create, data update, data delete, transaction, relationship dependency, business
significance. Identify important entities and operations.

---

## 8. BATCH AND SCHEDULER FUNCTIONALITY

For every scheduled/batch process identify: trigger, schedule, input, processing, business rule,
output, failure behavior, retry behavior, downstream impact.

---

## 9. MESSAGING FUNCTIONALITY

For Kafka or messaging: topic, producer/consumer, message purpose, trigger, payload, processing,
acknowledgement, retry, error handling, downstream effect.

---

## 10. EXTERNAL INTEGRATIONS

Document: external system, business purpose, trigger, request, response, authentication, timeout,
retry, error handling, business impact.

---

## 11. FUNCTIONAL STATE TRANSITIONS

Identify entities that have lifecycle/status changes. Use Mermaid state diagrams. Only document
states supported by evidence.

Example:

```
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PROCESSING
    PROCESSING --> SUCCESS
    PROCESSING --> FAILED
    FAILED --> RETRY
    RETRY --> PROCESSING
```

---

## 12. FUNCTIONAL FLOW DIAGRAMS

Use Mermaid.js for: process flow, sequence flow, state transition, decision flow, integration flow.

Example:

```
sequenceDiagram
    participant U as User
    participant API as API
    participant S as Service
    participant DB as Database

    U->>API: Request
    API->>S: Process
    S->>DB: Query
    DB-->>S: Result
    S-->>API: Response
    API-->>U: Response
```

---

## 13. FSD STRUCTURE

Generate:

**Functional Specification Document**

1. Document Information
2. Functional Scope
3. System Overview
4. Functional Architecture
5. Actors
6. Functional Requirements — use `PTPLIA-FR-XXX`
7. Functional Processes — purpose, trigger, precondition, input, processing, business rules, output, exception, postcondition
8. API Functional Specification
9. Batch and Scheduler Specification
10. Messaging Specification
11. External Integration Specification
12. Data Functional Specification
13. State Transitions
14. Error and Exception Handling
15. Security Functional Requirements
16. Functional Constraints
17. Current Behavior vs Documentation
18. Unknowns and Open Questions
19. Functional Traceability — BRD → FSD → Existing Component
20. Migration Functional Acceptance Criteria — what must remain functionally equivalent

---

## 14. CRITICAL RULE

The FSD describes existing functionality. It must NOT become a design document for Quarkus.

Do not replace "Existing Spring Behavior" with "Recommended Quarkus Behavior" — that belongs in
the TSD (`tsd-generation-prompt.md`).

---

## 15. FINAL QUALITY CHECK

Verify:

- all APIs documented
- all important processes documented
- batch documented
- scheduler documented
- messaging documented
- integrations documented
- important state transitions documented
- error behavior documented
- functional rules documented
- unknowns explicitly documented
- Mermaid syntax valid
- IDs use PTPLIA prefix
- no invented functionality

**Output ONLY the completed FSD document.**
