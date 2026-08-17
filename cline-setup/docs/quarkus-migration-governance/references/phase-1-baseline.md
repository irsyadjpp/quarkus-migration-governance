# Phase 1 — Baseline & Safety Net

Goal: capture "what the existing application actually does" so migrated behavior can be diffed
against it. This is not yet about proving the existing app is correct.

## 1. Branch and baseline tag

- Create `feature/migration`.
- Establish a `migration-baseline` tag (or equivalent commit reference) before any migration
  changes, so original and migrated implementations can be compared.

## 2. Technical baseline

Record: Java version, framework version, build tool version, dependency versions, database
version/schema, API version, Kafka/messaging config, external integrations, configuration,
deployment configuration, current test coverage.

## 3. Behavioral baseline

For each critical business scenario (create transaction, update transaction, process payment,
generate file, upload file, consume/publish Kafka message, execute batch, execute scheduler, call
external API...), record: Input, Expected Processing, Expected Output, Database Effect, External
Effect, Error Behavior.

## 4. Characterization testing

If existing tests are insufficient, write characterization tests **before** migrating. The
objective is to capture actual current behavior, not to assert it's correct:

```
Existing app:  Input A → Existing Processing → Output X
Migrated app:  Input A → Migrated Processing  → Output X   (compare against baseline)
```

## 5. Known-defect handling

If the existing implementation looks wrong, do **not** silently fix it during migration. Classify
as one of:

- `KNOWN_EXISTING_BEHAVIOR`
- `KNOWN_DEFECT`

A defect gets fixed as a separate, explicitly approved change — never bundled into the migration
diff. This is what keeps "migration" and "business change" distinguishable in review.

## 6. Migration tracking

Create a tracking item per component using `assets/migration-tracking-item-template.md`
(Migration ID, Component, Current/Target Technology, Reason, Risk, Effort, Impact, Decision,
Status, Test Status, Evidence, Reviewer).

## Exit criteria for Phase 1

- Baseline tag exists and is reachable for diffing.
- Technical + behavioral baseline recorded for every in-scope critical scenario.
- Characterization tests exist and pass against the **unmigrated** code.
- Any suspected pre-existing defects are classified and NOT silently fixed.
- Migration tracking items created for each component in scope.
