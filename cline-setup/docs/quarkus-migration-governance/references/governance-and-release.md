# Governance & Release

## Migration acceptance criteria

Migration is complete only when **all** of the following are true — use this as the literal
checklist when someone asks "is this migration done?":

- [ ] BRD / FSD / SRS completed
- [ ] Source code analyzed
- [ ] Business flow reconstructed
- [ ] Jira discrepancies identified
- [ ] Migration baseline established
- [ ] Characterization tests created for critical flows
- [ ] Framework migration completed
- [ ] Dependencies assessed
- [ ] Security assessment completed
- [ ] Unintended legacy framework residue removed
- [ ] Unit tests passed
- [ ] Integration tests passed
- [ ] Regression tests passed
- [ ] API compatibility validated
- [ ] Database behavior validated
- [ ] Transaction behavior validated
- [ ] Messaging behavior validated
- [ ] External integrations validated
- [ ] Security validated
- [ ] Performance validated
- [ ] Observability validated
- [ ] JaCoCo coverage ≥ 90%
- [ ] Container validated
- [ ] Kubernetes validated
- [ ] CI/CD validated
- [ ] Migration report completed
- [ ] Jira updated
- [ ] Reviewer approval obtained
- [ ] Rollback plan prepared

Equivalently:

```
Migration Done =
  Documentation Reconstructed
  + Behavior Baseline Established
  + Framework Migration Completed
  + Dependencies Validated
  + Legacy Residue Removed
  + Functional Equivalence Validated
  + Tests Passing
  + Coverage >= 90%
  + Security Validated
  + Performance Acceptable
  + Observability Validated
  + Deployment Validated
  + Rollback Ready
  + Review Approved
```

"It compiles under Quarkus now" is not the definition of done.

## Migration report structure

Use `assets/migration-report-template.md`. Sections: Current State, Target State, Migration
Scope, Dependency Changes (Removed/Added/Upgraded/Replaced), Behavior Changes (explicit list, or
"No intentional business behavior changes"), Known Existing Defects (pre-existing, intentionally
not fixed), Approved Exceptions, Testing Result, Performance Result (before/after), Security
Result, Deployment Result, Remaining Risks.

## Before/after comparison

Always produce a table like:

```
                    BEFORE       AFTER
Java                17           25
Framework           Spring       Quarkus
Startup             8 sec        3 sec
Memory              800 MB       450 MB
P95 Latency         250 ms       230 ms
Coverage            42%          92%
Spring Dependencies 18           0
Critical Tests      12           38
```

Investigate any unexpected regression before calling it done — an "acceptable-looking" average
can hide a critical-path regression.

## Rollback strategy

Define before production deployment: Rollback Trigger, Rollback Method, Rollback Owner, Rollback
Verification.

Typical triggers: critical functional regression, error rate exceeding agreed threshold,
significant latency regression, memory regression, critical integration failure, database
inconsistency, security issue, application instability.

The rollback process must be tested, or at minimum technically verified, before production
deployment — not assumed to work.

## Post-deployment validation

Compare production behavior against the Phase 1 baseline: application health, API health, DB
connectivity, messaging, external integrations, logs, metrics, errors, latency, resource usage.

## Governance & roles

```
Developer → Reviewer → Lead/Architect → Business/Product Owner
```

- **Developer** — source analysis, migration, testing, documentation, evidence.
- **Reviewer** — code review, migration correctness, test review, behavior comparison.
- **Lead/Architect** — architecture decisions, high-risk migration decisions, exceptions,
  technology replacement decisions.
- **Business/Product Owner** — business behavior confirmation, requirement clarification,
  intentional behavior-change approval.

Don't let a Developer unilaterally approve a REQUIRES_CONFIRMATION item or a Medium/High risk
decision from Phase 2 — route it to the right role.
