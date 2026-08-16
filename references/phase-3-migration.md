# Phase 3 — Framework & Code Migration

## 1. Upgrade prerequisites

Upgrade only what Phase 2 assessed and approved: Java, Maven/Gradle, framework, dependency
versions, build plugins. No un-assessed prerequisite changes.

## 2. OpenRewrite — automate the deterministic parts only

Use OpenRewrite for package changes, annotation changes, API changes, dependency changes, known
framework transformations, repetitive mechanical refactoring.

**OpenRewrite is an accelerator, not the migration strategy.** Business logic still needs manual
engineering review — don't treat a clean OpenRewrite run as "done."

After running approved recipes:

```
Compile → Review Diff → Run Static Analysis → Run Tests → Review Behavioral Changes
```

Never accept a large automated diff without reading it.

## 3. Manual Quarkus migration

Migrate by hand, with particular attention to: dependency injection, configuration, transaction
management, persistence, REST, security, messaging, scheduling, batch processing, file
processing, exception handling, external integrations, lifecycle behavior. These are exactly the
areas where an annotation swap can silently change semantics.

> Use `spring-to-quarkus-mapping.md` (or `grails-to-quarkus-mapping.md` for Grails sources) for
> the concrete annotation/API-by-API mapping while doing this — don't rely on memory or IDE
> auto-suggestion for framework-specific annotation equivalents, several look like drop-in swaps
> but change behavior (e.g. `@Transactional(readOnly=true)`, Kafka manual-ack semantics).

## 4. Preserve business logic — sequence matters

```
Migration → Validation → Stabilization → Refactoring        ✅ (failures stay diagnosable)

Migration + Architecture Rewrite + Business Logic Rewrite + Optimization   ❌ (all at once)
```

Don't refactor business logic "while you're in there." If a task starts drifting into
architecture rewrite or optimization mid-migration, stop and split it into a separate,
post-stabilization change (Rule 4 / Rule 9 in SKILL.md).

## 5. Remove legacy framework residue

After migration, scan the whole project (including transitive dependencies) for unintended:
Spring dependencies/imports/annotations/configuration/test utilities/properties/XML, Grails
dependencies/configuration/plugins, and other legacy framework resources.

Target: **zero unintended legacy framework dependencies or implementation patterns.** Anything
remaining must be an explicit, documented exception from Phase 2, not an oversight.

## 6. Package and naming standardization

Only after the framework migration is structurally stable: package naming, class naming,
interface naming, DTO/resource/service/repository naming, configuration naming. Don't do broad
naming refactors before the migration itself has settled — it makes diffs unreadable and hides
real regressions.

> For the formal package architecture / class responsibility / OpenRewrite strategy document, see
> `document-generation/tsd-generation-prompt.md` sections 7 and 13–17.

## Exit criteria for Phase 3

- Only assessed/approved prerequisite upgrades applied.
- OpenRewrite diff reviewed line-by-line, not rubber-stamped.
- DI, transactions, persistence, REST, security, messaging, scheduling, batch, file processing,
  exception handling, integrations, and lifecycle hooks manually reviewed against Phase 0/1
  baseline behavior.
- No unintended legacy framework residue remains (or it's an explicit Phase 2 exception).
- Naming standardization happened after — not during — the core framework migration.
