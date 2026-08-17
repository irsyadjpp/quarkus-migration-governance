# Quarkus Migration Governance — Cline Rules

> **[Verify]** Cline loads this file into context for every task in this workspace — unlike
> Claude Agent Skills, there is no formal "only load if relevant" mechanism as far as I can
> confirm. Keep this file itself compact; the detailed reference files below are NOT auto-loaded.
> Cline must be explicitly told to open them (it has a file-reading tool and will use it when
> instructed), but this depends on instruction-following, not a first-class on-demand-loading
> protocol like Claude Code's. Confirm current behavior against your Cline version's docs.
>
> **[Likely, unverified]** Cline supports both a single `.clinerules` file and a `.clinerules/`
> folder of multiple `.md` files. If this folder isn't being picked up in your Cline version,
> merge this file's content into a single `.clinerules` file at the repo root instead.

## When this applies

Any task in this repo involving migrating a Spring Boot, Spring Framework, or Grails service to
Quarkus: assessing migration effort/risk, writing migration code, reviewing a migration diff,
generating a BRD/FSD/SRS/TSD, or answering "is this migration done."

## Core principle (non-negotiable)

Migration must preserve existing business behavior unless a behavior change is explicitly
identified, documented, approved, and tested as a separate change. Never mix Migration + Bug Fix
+ Business Change + Refactoring + Dependency Upgrade in one change without explicit approval.

## The 10 rules

1. Do not migrate blindly — understand existing behavior before changing it.
2. Do not assume documentation is correct — code, config, DB, Jira, and prod behavior may conflict.
3. Do not assume code behavior is correct — classify defects (`KNOWN_EXISTING_BEHAVIOR` /
   `KNOWN_DEFECT`), don't silently fix them.
4. Do not mix migration with feature development, business rule changes, or large refactors.
5. OpenRewrite is an accelerator, not the migration strategy — business logic needs manual review.
6. Coverage is not correctness — 90% JaCoCo does not prove functional equivalence.
7. Preserve behavior by default — intentional changes require explicit approval.
8. Every exception (remaining legacy dependency/pattern) must be documented with a reason.
9. Prefer incremental migration — divide into independently verifiable components.
10. Evidence must accompany decisions: Observation → Evidence → Decision → Reason → Impact → Validation.

## Confidence tagging

Tag every reconstructed requirement/behavior claim: `CONFIRMED` / `INFERRED` / `UNKNOWN` /
`REQUIRES_CONFIRMATION`. Never present `INFERRED` as `CONFIRMED`.

## Before doing migration work: open the matching reference file

Use your file-reading tool to open the file below **before** proceeding — do not rely on this
summary alone, it omits detail on purpose. Paths are relative to repo root.

| Task | File to read |
|---|---|
| Understanding legacy behavior, reconstructing BRD/FSD/SRS content informally | `docs/quarkus-migration-governance/references/phase-0-discovery.md` |
| Setting up a migration baseline, characterization tests, known-defect classification | `docs/quarkus-migration-governance/references/phase-1-baseline.md` |
| Framework/dependency/license/security assessment, effort vs. risk | `docs/quarkus-migration-governance/references/phase-2-assessment.md` |
| Writing the actual migration code | `docs/quarkus-migration-governance/references/phase-3-migration.md`, then **`spring-to-quarkus-mapping.md`** (Spring source) or **`grails-to-quarkus-mapping.md`** (Grails source) in the same folder |
| Testing, regression, deployment/K8s/CI-CD validation | `docs/quarkus-migration-governance/references/phase-4-validation.md` |
| Acceptance criteria, migration report, rollback strategy, "is this done?" | `docs/quarkus-migration-governance/references/governance-and-release.md` |
| Generating a formal BRD, FSD, SRS, or TSD document as a deliverable | `docs/quarkus-migration-governance/references/document-generation-guide.md` first, then the matching `brd-generation-prompt.md` / `fsd-generation-prompt.md` / `srs-generation-prompt.md` / `tsd-generation-prompt.md` — open and follow that file's **entire** content verbatim; it is a complete, standalone prompt, not a summary. |

`PTPLIA` = PT Prudential Life Indonesia — the project-specific ID prefix used throughout
(`PTPLIA-BR-XXX`, `PTPLIA-SRS-FR-XXX`, `PTPLIA-ADR-XXX`, etc.). Do not invent a different prefix;
see `document-generation-guide.md` for the full table.

## Relationship to other rules in this repo

If this repo also has a Quarkus code-standard rules file (constructor injection, Repository
pattern, `GenerationType.SEQUENCE`, DTO-as-record, etc.), that governs ongoing code style — this
file governs migration process and sequencing, and the mapping files above govern
annotation/API-level migration specifics. If any of them disagree on a specific point, flag it
explicitly rather than silently picking one.
