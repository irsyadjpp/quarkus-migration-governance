# Phase 0 — Reverse Engineering & Discovery

Goal: before touching any code, reconstruct what the existing system actually does. Existing
documentation, Jira, and even class names are evidence, not ground truth — actual implementation
is the primary technical source of truth.

## 1. System inventory

Capture, per application:

Java version, framework + version, build tool version, modules, package structure, dependencies,
database + schemas, REST APIs, messaging/Kafka topics, schedulers, batch processes, file
processing, SFTP, external APIs, auth/authz, configuration, environment variables,
Docker/Podman, Kubernetes, CI/CD, logging, monitoring, tracing.

Output: an **Existing System Inventory** document.

## 2. Source code analysis

Trace both flow shapes through the codebase:

```
Controller/Resource → Service → Repository → Database
Event → Consumer → Business Logic → Database/External Service
```

For each, identify: business rules, validation, transaction boundaries, error handling, retry
mechanisms, concurrency, async processing, batch processing, file processing, integration logic,
security rules, configuration behavior.

Do not assume class names reflect actual responsibilities — read the implementation.

## 3. Business flow reconstruction

Reconstruct from evidence: source code, configuration, database, existing docs, Jira, logs, API
definitions, integration configuration, production behavior, stakeholder input.

Identify: actors, business processes, business rules, inputs/outputs, validations, decisions,
integrations, database operations, failure/exception scenarios.

## 4. Documentation reconstruction (BRD / FSD / SRS)

Generate documents describing the **existing** system — not the desired future one. Tag every
requirement with a confidence level (see SKILL.md): CONFIRMED / INFERRED / UNKNOWN /
REQUIRES_CONFIRMATION. Never present INFERRED behavior as a confirmed requirement.

**When the deliverable is the actual formal document** (not just internal understanding), do not
improvise the structure from this summary. Open and read the full contents of the matching file —
`brd-generation-prompt.md`, `fsd-generation-prompt.md`, or `srs-generation-prompt.md` (in that
order if generating more than one) — with your file tool, and follow it as written. This paragraph
is a pointer, not a substitute; the target files carry the full section structure, PTPLIA ID
conventions, and Mermaid diagram requirements that are mandatory and not repeated here. See
`document-generation-guide.md` for how the three fit together and how they relate to TSD.

## 5. Jira / documentation reconciliation

Cross-check code ↔ Jira ↔ documentation. Produce a discrepancy list, e.g.:

```
DISC-001
Code contains SFTP upload behavior.
No corresponding Jira requirement found.
Status: REQUIRES_CONFIRMATION
```

Look for: requirements in Jira but missing from code, behavior in code but missing from Jira,
docs inconsistent with implementation, obsolete tickets, obsolete docs, undocumented business
rules, undocumented integrations.

Existing Jira is evidence, not automatically the complete source of truth.

## Exit criteria for Phase 0

- System inventory complete.
- Controller→Service→Repository→DB and Event→Consumer→Logic→DB/External traced for the
  component(s) in scope.
- BRD/FSD/SRS drafted with every requirement confidence-tagged.
- Discrepancy list produced and open items routed to BA/PO for REQUIRES_CONFIRMATION items.

Do not proceed to Phase 1 baselining for a component whose behavior is still largely UNKNOWN or
REQUIRES_CONFIRMATION — that's a signal to go back to stakeholders, not to start migrating.
