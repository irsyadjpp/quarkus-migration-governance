# Migration Tracking Item Template

Use one of these per component/dependency being migrated (Phase 1, section 6).

```
Migration ID:          MIGRATION-XXX
Component:
Current Technology:
Target Technology:
Reason:
Risk:                  [Low | Medium | High]
Estimated Effort:
Impact:
Decision:               [Approved | Rejected | Deferred]
Implementation Status:  [Not Started | In Progress | Done]
Test Status:            [Not Started | In Progress | Passed | Failed]
Evidence:
Reviewer:
```

Example:

```
Migration ID:          MIGRATION-001
Component:              Authentication
Current Technology:     Spring Security
Target Technology:      Quarkus Security / OIDC
Reason:                 Framework migration — remove Spring dependency
Risk:                   Medium
Estimated Effort:       2 days
Impact:                 All authenticated endpoints
Decision:               Approved
Implementation Status:  In Progress
Test Status:            Not Started
Evidence:                (link to Phase 0 discovery notes / auth flow trace)
Reviewer:                (name)
```
