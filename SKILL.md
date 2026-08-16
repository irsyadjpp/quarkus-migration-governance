---
name: quarkus-migration-governance
description: Governance process for migrating legacy apps (Spring Boot, Spring Framework, Grails, older Quarkus) to Quarkus. Use whenever the user asks to migrate/port/convert a legacy Java or Groovy service to Quarkus, plans a migration, assesses migration effort/risk, sets up a migration baseline, reviews a migration PR/diff, defines a rollback strategy, asks "is this migration done", reconstructs requirements from legacy source, reconciles Jira vs. implementation, runs characterization tests, evaluates OpenRewrite recipes, or produces a migration report. Explicitly use when the user asks to generate/write/draft a BRD, FSD, SRS, or TSD (Business/Functional/Software Requirements or Technical Specification Document) for a migration, or mentions "PTPLIA" documents. NOT for greenfield Quarkus dev with no legacy source, or pure code-style questions — use a code-standards skill for those.
license: Internal use — Irsyad / PT Prudential Life Indonesia migration program.
---

# Quarkus Migration Governance

Process discipline for porting legacy Spring Boot / Spring Framework / Grails / older-Quarkus
services to Quarkus 3.x, without silently changing business behavior.

## Core principle (non-negotiable)

> Migration must preserve existing business behavior unless a behavior change is explicitly
> identified, documented, approved, and tested as a separate change.

Every task this skill touches must classify itself as exactly one of:

| Type | Allowed to change behavior? |
|---|---|
| Migration | No |
| Bug Fix | No — tracked and approved separately |
| Business Change | Yes — requires explicit BA/PO approval |
| Refactoring | No — structure only |
| Dependency Upgrade | No, unless the upgrade itself is the approved change |

**Never mix these in one migration scope.** If a task looks like "migrate + fix a bug + change a
rule", stop and split it into separate tracked items before writing code.

## Before doing anything: figure out where in the lifecycle you are

This is a 5-phase, sequential process. Don't jump to Phase 3 (code migration) just because that's
what was asked — check whether Phase 0/1 evidence already exists for the component in question.
If it doesn't, produce it first; skipping it is how migrations silently change behavior.

```
PHASE 0  Reverse Engineering & Discovery   → references/phase-0-discovery.md
PHASE 1  Baseline & Safety Net             → references/phase-1-baseline.md
PHASE 2  Migration Assessment & Planning   → references/phase-2-assessment.md
PHASE 3  Framework & Code Migration        → references/phase-3-migration.md
PHASE 4  Validation & Release              → references/phase-4-validation.md
```

Read only the phase file(s) relevant to the current task — don't load all five into context for
a single question. Each phase file is self-contained and states its own inputs/outputs.

| If the user is asking about... | Read |
|---|---|
| Understanding what a legacy service actually does, BRD/FSD/SRS, Jira vs. code discrepancies | `references/phase-0-discovery.md` |
| Baseline tags, characterization tests, known-defect vs. known-behavior classification | `references/phase-1-baseline.md` |
| Framework/dependency/license/security assessment, effort vs. risk, target architecture mapping | `references/phase-2-assessment.md` |
| OpenRewrite, manual Quarkus conversion, removing Spring/Grails residue, naming cleanup | `references/phase-3-migration.md` |
| Annotation-by-annotation / API-by-API mapping while writing the actual migration (Spring→Quarkus) | `references/spring-to-quarkus-mapping.md` |
| Grails-specific migration (GORM, dynamic finders, controllers, plugins, native-image risk) | `references/grails-to-quarkus-mapping.md` |
| Testing, regression, contract/DB/transaction/messaging validation, coverage, container/K8s/CI-CD | `references/phase-4-validation.md` |
| "Is this migration done?", acceptance criteria, migration report, rollback plan, governance/roles | `references/governance-and-release.md` |
| Deliverable is a formal BRD / FSD / SRS / TSD document (not just internal understanding) | `references/document-generation/README.md`, then the matching `*-generation-prompt.md` |

## The 10 rules (apply at every phase)

1. Do not migrate blindly — understand existing behavior before changing it.
2. Do not assume documentation is correct — code, config, DB, Jira, and prod behavior may conflict.
3. Do not assume code behavior is correct — existing behavior can contain defects; classify, don't silently fix.
4. Do not mix migration with feature development, business rule changes, or large refactors.
5. OpenRewrite is an accelerator, not the migration strategy — business logic needs manual judgment.
6. Coverage is not correctness — 90% JaCoCo does not prove functional equivalence.
7. Preserve behavior by default — intentional changes require explicit approval.
8. Every exception (remaining legacy dependency/pattern) must be documented with a reason.
9. Prefer incremental migration — divide into independently verifiable components.
10. Evidence must accompany decisions — record Observation → Evidence → Decision → Reason → Impact → Validation, not just the conclusion.

## Requirement / evidence confidence tags

When reconstructing behavior (Phase 0) or documenting a decision anywhere else, tag every claim:

- **CONFIRMED** — directly supported by code, config, DB, or reliable documentation.
- **INFERRED** — logically inferred from implementation but not explicitly documented.
- **UNKNOWN** — cannot be determined reliably.
- **REQUIRES_CONFIRMATION** — appears to exist but needs sign-off from BA/PO/Lead/stakeholder.

Never present INFERRED as CONFIRMED. This is the same discipline as this workspace's confidence
tagging in the Quarkus code-standard rulebook — apply it consistently.

## Formal document generation (BRD → FSD → SRS → TSD)

When the task is "produce the actual BRD/FSD/SRS/TSD document" — not just informal understanding
for Phase 0–4 work — hand the matching prompt in `references/document-generation/` to the coding
agent **verbatim** and let it output only that document:

```
brd-generation-prompt.md → fsd-generation-prompt.md → srs-generation-prompt.md → tsd-generation-prompt.md
```

Read `references/document-generation/README.md` first — it has the shared methodology (source-of-truth
ordering, confidence tagging, Mermaid-only diagrams, never-invent rules) and the full `PTPLIA-*` ID
prefix table so the four documents stay traceable into each other and into code/tests without ID
collisions. `PTPLIA` = PT Prudential Life Indonesia — this prefix is project-specific; replace it
before reusing this skill for a different engagement.

These four prompts are a distinct mode from the phase files above: phase files govern how the
agent behaves *while doing* migration work, the four prompts govern producing a *formal
deliverable document*. TSD in particular consolidates Phase 2/3/4 content into one document — see
the README for exactly how they map, so you don't duplicate or contradict the phase files when
both exist in context.

## Output templates

- `assets/migration-tracking-item-template.md` — one entry per component/dependency being migrated.
- `assets/migration-report-template.md` — final report structure (current/target state, behavior
  changes, known defects, exceptions, test/perf/security/deployment results, remaining risks).

## Relationship to other skills in this workspace

This skill governs **process and sequencing** (what evidence to gather, in what order, with what
sign-off) for a migration effort. It does not define Quarkus coding conventions (constructor
injection, Repository pattern, `GenerationType.SEQUENCE`, DTO-as-record, etc.) — those live in the
separate Quarkus code-standard skill. If both are enabled, code-level questions should defer to
the code-standard skill; migration-sequencing questions should defer to this one. Flag it if they
ever appear to contradict each other rather than picking one silently.

`references/spring-to-quarkus-mapping.md` and `references/grails-to-quarkus-mapping.md` sit
between the two: they're annotation/API-level, like the code-standard skill, but scoped
specifically to migration execution (Phase 3) rather than ongoing greenfield style. If the
code-standard skill's Spring↔Quarkus reference table says something different from these files,
treat it as a conflict to resolve explicitly — check both before finalizing a mapping decision,
don't assume either one is automatically authoritative.
