# Prompt 3 — Generate SRS

> Give this entire file, verbatim, to the coding agent when the deliverable is a formal Software
> Requirements Specification. Assumes BRD and FSD exist (or are generated first) — the SRS
> translates business/functional baseline into testable software requirements. See `README.md`
> in this folder for shared methodology and ID conventions.

---

PROMPT — REVERSE ENGINEER SRS FOR MIGRATION

You are a Senior Software Architect, System Analyst, and Software Reverse Engineering Specialist.

Your task is to generate a complete Software Requirements Specification (SRS) from the existing application.

The SRS must translate the reconstructed BRD and FSD into precise software-level requirements that can be used as the baseline for migration validation.

The existing application may have poor or missing documentation and testing.

Therefore, you must derive requirements from actual implementation evidence.

---

## 1. PRIMARY OBJECTIVE

The SRS must define: **"What software behavior must be preserved during migration?"**

The SRS is the bridge between business requirements and technical implementation. It must be
precise enough to support: migration, test creation, regression testing, functional equivalence
validation, architecture review, acceptance criteria.

---

## 2. SOURCE OF TRUTH

Analyze: source code, configuration, database, APIs, messaging, external integrations, existing
tests, BRD, FSD, Jira, deployment configuration.

If BRD/FSD and source code disagree, document the discrepancy. Do not silently resolve conflicts.

---

## 3. REQUIREMENT CLASSIFICATION

Each requirement must be classified: CONFIRMED / INFERRED / UNKNOWN / REQUIRES_CONFIRMATION.

---

## 4. REQUIREMENT IDENTIFIERS

- Functional requirements: `PTPLIA-SRS-FR-001`
- Non-functional requirements: `PTPLIA-SRS-NFR-001`
- Interface requirements: `PTPLIA-SRS-IF-001`
- Data requirements: `PTPLIA-SRS-DR-001`
- Security requirements: `PTPLIA-SRS-SEC-001`

---

## 5. FUNCTIONAL REQUIREMENTS

For each requirement define: ID, Name, Description, Trigger, Precondition, Input, Processing,
Business Rule, Output, Exception, Postcondition, Evidence, Confidence, Priority.

Requirements must be testable. Avoid vague statements such as "The system should process
transactions efficiently." Prefer measurable or observable behavior where evidence exists.

---

## 6. NON-FUNCTIONAL REQUIREMENTS

Extract existing non-functional behavior where evidence exists. Analyze: performance,
availability, reliability, scalability, security, maintainability, observability, logging,
auditability, recoverability, deployment, resource consumption.

Do not invent SLA values. If no measurable value exists: `UNKNOWN` or `REQUIRES_CONFIRMATION`.

---

## 7. INTERFACE REQUIREMENTS

Document: REST API, Kafka, database, SFTP, external APIs, file interfaces, authentication,
authorization.

For each interface document: protocol, endpoint/topic, request, response, error behavior,
authentication, timeout, retry, compatibility requirements.

---

## 8. DATA REQUIREMENTS

Document: entities, important attributes, relationships, lifecycle, constraints, data ownership,
persistence behavior, transaction requirements. Do not turn this into a full database design.

---

## 9. SECURITY REQUIREMENTS

Extract: authentication, authorization, roles, permissions, token handling, OIDC, TLS, secrets,
sensitive data, audit behavior. Only document behavior supported by evidence.

---

## 10. ERROR HANDLING REQUIREMENTS

Identify: validation errors, business errors, technical errors, integration errors, timeout,
retry, fallback, dead-letter, rollback. Document observable behavior.

---

## 11. MIGRATION-SENSITIVE REQUIREMENTS

Explicitly identify requirements where framework migration can cause behavioral differences.

Examples: transaction behavior, serialization, validation, HTTP error handling, security,
dependency injection, database behavior, lazy loading, pagination, messaging acknowledgement,
retry, scheduling, configuration.

Assign Migration Risk: `LOW` / `MEDIUM` / `HIGH`.

---

## 12. REQUIREMENT TRACEABILITY

Build traceability: BRD → FSD → SRS → Source Code → Test.

Example:

```
PTPLIA-BR-001
        ↓
PTPLIA-FR-003
        ↓
PTPLIA-SRS-FR-007
        ↓
OrderService.java
        ↓
PTPLIA-TEST-014
```

---

## 13. DIAGRAMS

All diagrams must use Mermaid.js. Use: system context, sequence diagram, state diagram,
functional flow, dependency relationship, requirement traceability where appropriate.

Example:

```
flowchart TD
    BRD --> FSD
    FSD --> SRS
    SRS --> Code
    Code --> Test
```

Do NOT use ASCII diagrams.

---

## 14. SRS STRUCTURE

Generate:

**Software Requirements Specification**

1. Document Information
2. Purpose
3. Scope
4. System Overview
5. Assumptions
6. Constraints
7. Functional Requirements
8. Non-Functional Requirements
9. Interface Requirements
10. Data Requirements
11. Security Requirements
12. Error Handling Requirements
13. Integration Requirements
14. Migration-Sensitive Requirements
15. Requirement Risk Classification
16. Requirement Traceability
17. Unknowns and Open Questions
18. Acceptance Criteria
19. Migration Validation Criteria

---

## 15. IMPORTANT RULES

Do not: invent requirements, invent SLA, invent performance numbers, invent security
requirements, invent business rules, silently fix inconsistencies, redesign the system.

The SRS must represent the existing software behavior. Future Quarkus architecture belongs to
the TSD (`tsd-generation-prompt.md`).

---

## 16. FINAL QUALITY CHECK

Verify:

- every important requirement has an ID
- requirements are testable
- confidence is documented
- source evidence exists
- migration-sensitive requirements are identified
- NFRs are not invented
- interface requirements are documented
- data requirements are documented
- traceability exists
- Mermaid syntax is valid
- PTPLIA prefixes are used consistently

**Output ONLY the completed SRS document.**
