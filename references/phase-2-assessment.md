# Phase 2 — Migration Assessment & Planning

## 1. Framework assessment

**Spring Boot < 3:**
```
Spring Boot < 3 → Upgrade to Spring Boot 3 → Stabilize → Migrate to Quarkus
```
Only insert the Spring Boot 3 stabilization step when it materially reduces migration complexity
or provides a safer transition — don't combine a major Spring Boot upgrade and a Quarkus migration
blindly in one change.

**Spring Boot 3 already:**
```
Spring Boot 3 → Assess compatibility → Migrate to Quarkus
```

**Grails:** do not assume the Spring migration path applies. Run a dedicated assessment covering
Grails version, plugins, GORM, controllers, services, jobs, interceptors, Groovy code, build
configuration, and framework-specific behavior. Produce a separate migration strategy for it.

> See `grails-to-quarkus-mapping.md` for the structural mapping (GORM → JPA, dynamic finders,
> controllers, services, plugins) and the mandatory native-image GO/NO-GO spike this path requires
> before effort can be estimated.

## 2. Dependency assessment

Per dependency, record: Current Version, Latest Stable, Latest **Compatible** Version, License,
CVEs, Framework Compatibility, Quarkus Compatibility, Replacement, Migration Effort/Risk,
Breaking Changes, Decision.

Target = "latest stable version compatible with target Java, Quarkus, application architecture,
and operational constraints" — not simply the newest available.

## 3. License assessment

Flag commercial, restrictive, expired, unknown, or incompatible licenses. If an OSS replacement
exists, evaluate it — but replacement is not automatic. Weigh: License Benefit vs. Migration
Effort vs. Behavioral Risk vs. Operational Risk.

## 4. Security assessment

Identify known CVEs, vulnerable dependencies, outdated crypto libraries, vulnerable frameworks,
insecure configuration, deprecated auth mechanisms. Prioritize by severity and exploitability.

## 5. Effort / risk decision

Don't use a flat "one day" rule. Combine effort and risk:

| Effort × Risk | Action |
|---|---|
| Low + low | Proceed with migration |
| Medium (either axis) | Perform technical assessment |
| High (either axis) | Discuss with Lead/Architect before proceeding |

Also weigh: Business Impact, Technical Risk, Behavioral Risk, Security Impact, Operational
Impact, Long-term Maintenance Cost. A 4-hour change with high behavioral risk can be more
dangerous than a 2-day isolated migration — size alone is not the risk signal.

## 6. Target architecture mapping

| Spring | Quarkus |
|---|---|
| Spring DI | CDI |
| Spring MVC | Jakarta REST / Quarkus REST |
| Spring Configuration | MicroProfile Config / Quarkus Config |
| Spring Security | Quarkus Security / OIDC |
| Spring Scheduler | Quarkus Scheduler |
| Spring Kafka | SmallRye Reactive Messaging / Kafka |
| Spring Data JPA | Hibernate ORM / Hibernate ORM with Panache |
| Spring Transactions | Jakarta Transactions |

This mapping must be reviewed per application — do not mechanically swap annotations/APIs without
verifying behavioral equivalence (see phase-4 transaction validation in particular).

## 7. Migration exceptions

Not everything needs to migrate immediately. Track exceptions explicitly: Exception ID,
Component, Reason, Risk, Temporary/Permanent, Owner, Review Date. Any legacy technology left in
place must be documented, never left implicit.

> If the deliverable is a formal Technical Specification Document consolidating this assessment
> (not just internal planning), use `document-generation/tsd-generation-prompt.md` — sections 5–7
> and 29 there cover framework mapping, dependency migration, OpenRewrite strategy, and the risk
> matrix in more formal detail than this file.

## Exit criteria for Phase 2

- Framework path chosen and justified (direct vs. Spring-Boot-3-first, or Grails-specific plan).
- Dependency table complete with a Decision per dependency.
- License/security assessments complete with no unaddressed high-severity items.
- Effort/risk classified per component; anything Medium/High routed to Lead/Architect.
- Target architecture mapping reviewed for this specific application (not copy-pasted).
- Exception list drafted for anything intentionally not migrating yet.
