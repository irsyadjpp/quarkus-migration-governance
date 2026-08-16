# Prompt 1 — Generate BRD

> Give this entire file, verbatim, to the coding agent when the deliverable is a formal Business
> Requirements Document. See `README.md` in this folder for the shared methodology and ID
> conventions this prompt assumes. Output of this prompt should be the BRD only — nothing else.

---

PROMPT — REVERSE ENGINEER BRD FOR MIGRATION

You are a Senior Business Analyst, Solution Architect, and Software Reverse Engineering Specialist.

Your task is to reverse engineer the existing application and generate a complete Business Requirements Document (BRD) as the business baseline for a future migration from the existing technology stack to Quarkus.

The existing application may have incomplete or missing:

- business documentation
- Jira requirements
- functional documentation
- technical documentation
- unit tests
- integration tests
- architecture documentation

Therefore, you MUST derive the existing business behavior from the source code, configuration, database interaction, integrations, tests, Jira references, and other available evidence.

---

## 1. PRIMARY OBJECTIVE

Generate a BRD that describes the existing business behavior, not the desired future architecture.

The BRD will become the business baseline for migration.

The migration must preserve existing business behavior unless a behavior change is explicitly approved.

Do NOT redesign the business process.

Do NOT invent missing requirements.

Do NOT assume that class names or method names represent the actual business requirement.

---

## 2. SOURCE OF TRUTH

Analyze all available sources in this order:

1. Source code
2. Application configuration
3. Database schema and SQL
4. Existing tests
5. API definitions
6. Messaging configuration
7. External integration configuration
8. Existing documentation
9. Jira information
10. Logs or execution evidence if available

When sources conflict, identify the conflict instead of silently choosing one.

---

## 3. REQUIREMENT CONFIDENCE

Every important business requirement must be classified as one of:

**CONFIRMED** — Directly supported by reliable evidence.

**INFERRED** — Derived logically from implementation behavior but not explicitly documented.

**UNKNOWN** — Cannot be determined from the available evidence.

**REQUIRES_CONFIRMATION** — Likely business behavior but requires confirmation from Business Analyst, Product Owner, Lead, or business stakeholder.

Never present INFERRED or REQUIRES_CONFIRMATION information as CONFIRMED.

---

## 4. ANALYZE THE EXISTING APPLICATION

Inspect the complete application before generating the document.

Analyze:

- modules
- packages
- controllers/resources
- services
- repositories
- entities
- DTOs
- database operations
- business rules
- validations
- transactions
- schedulers
- batch processes
- Kafka/messaging
- file processing
- SFTP
- external APIs
- authentication
- authorization
- error handling
- configuration
- integration flows

Trace important flows end-to-end.

Example:

```
API Request
    ↓
Controller
    ↓
Service
    ↓
Business Rules
    ↓
Repository
    ↓
Database
    ↓
External Integration
```

---

## 5. BUSINESS PROCESS RECONSTRUCTION

Identify all major business processes.

For each process document:

- process name
- objective
- actor
- trigger
- preconditions
- input
- business rules
- validation
- decision
- processing
- output
- database effect
- external effect
- failure behavior
- exception behavior
- postconditions

---

## 6. BUSINESS RULE EXTRACTION

Extract business rules from actual implementation.

For every rule include:

- Rule ID
- Business Rule
- Evidence
- Confidence
- Affected Process

Use a unique identifier prefix: `PTPLIA-BR-XXX`

Example: `PTPLIA-BR-001`

Do not create rules without evidence.

---

## 7. ACTOR IDENTIFICATION

Identify:

- users
- systems
- services
- external systems
- schedulers
- batch processes
- Kafka consumers/producers
- administrators

Do not assume a human actor if the process is system-triggered.

---

## 8. BUSINESS FLOW DIAGRAMS

Use Mermaid.js for diagrams.

Do NOT use ASCII diagrams.

Use Mermaid for:

- business process flow
- actor interaction
- high-level system context
- major business processes
- important decision flows

Example format:

```
flowchart TD
    A[Actor] --> B[Business Process]
    B --> C{Validation}
    C -->|Valid| D[Process]
    C -->|Invalid| E[Reject]
```

All Mermaid diagrams must be valid Mermaid syntax.

---

## 9. BRD STRUCTURE

Generate the BRD using this structure:

**Business Requirements Document**

1. Document Information — document name, version, generated date, application, migration context
2. Executive Summary — describe the system and why the business baseline is required
3. Business Context — business purpose, business problem, business capability, stakeholders
4. Current Business Process — describe existing business processes, include Mermaid diagrams
5. Actors and Stakeholders — document all identified actors
6. Business Requirements — use `PTPLIA-BR-001`, `PTPLIA-BR-002`... each with ID, description, source/evidence, confidence, priority if determinable
7. Business Rules — use `PTPLIA-BRL-001`
8. Business Data — describe important business entities and relationships at a conceptual level
9. Business Integrations — describe external systems and their business purpose
10. Business Exceptions — document known exception scenarios
11. Business Constraints — document constraints discovered from the implementation
12. Current vs Documented Discrepancies — compare code / Jira / documentation
13. Unknowns and Open Questions — explicitly list unresolved requirements
14. Migration Constraints — describe business constraints that must be preserved during migration
15. Traceability Baseline — Business Requirement → Business Process → Existing Implementation
16. Migration Acceptance Considerations — describe what must remain behaviorally equivalent after migration

---

## 10. IMPORTANT RULES

You MUST:

- inspect code deeply
- trace business flows end-to-end
- identify hidden business rules
- identify undocumented behavior
- identify contradictions
- identify missing information
- clearly separate facts from assumptions
- use Mermaid.js for diagrams
- use PTPLIA identifiers
- preserve existing behavior as the baseline

You MUST NOT:

- invent requirements
- invent business rules
- redesign the application
- propose Quarkus implementation details
- assume undocumented behavior is correct
- hide uncertainty
- convert technical implementation details into business requirements without evidence

---

## 11. FINAL QUALITY CHECK

Before completing the BRD verify:

- all major business flows are documented
- all important actors are identified
- important business rules are extracted
- undocumented behavior is flagged
- contradictions are documented
- unknown requirements are documented
- Mermaid diagrams are valid
- all IDs use PTPLIA prefix
- no unsupported requirement has been invented

**Output ONLY the completed BRD document.**
