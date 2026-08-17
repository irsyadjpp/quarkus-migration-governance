# Grails → Quarkus Mapping

> Execution reference for the Grails-specific migration path (Phase 2, section "Grails" — do not
> apply the Spring mapping table to a Grails app; Grails sits on Spring underneath but its
> conventions (GORM, dynamic finders, closures-as-controller-actions) have no annotation-level
> equivalent). Read `spring-to-quarkus-mapping.md` too — a Grails app's underlying transaction
> and DI behavior is still Spring, but its domain/controller/service layers need structural
> rewrite, not translation.

## 0. The decision that gates everything else: native-image / Groovy compatibility

**This must be resolved before estimating effort for anything else in this file.** Groovy's
dynamic typing and metaprogramming (used pervasively by GORM) rely on runtime reflection and
sometimes runtime class generation. This is frequently incompatible with GraalVM native-image
ahead-of-time compilation.

Run a **Day-1 GO/NO-GO spike**: attempt a minimal native-image build of a representative slice of
the app (one domain class, one GORM query, one controller) before committing to a migration
timeline. Outcomes:

- **GO** — native image works with reasonable `@RegisterForReflection`/reflection-config effort → proceed with per-component migration below.
- **NO-GO** — either drop the native-image target for this service (JVM mode only) or budget
  significantly more effort for reflection configuration and metaprogramming removal. Escalate to
  Lead/Architect (Phase 2, effort/risk decision) — don't let this surface mid-migration.

This spike result determines whether the rest of this table is "convert GORM to JPA" (moderate
effort) or "convert GORM to JPA *and* eliminate Groovy metaprogramming patterns that don't survive
AOT" (high effort).

## 1. Domain classes (GORM) → JPA entities

| Grails | Quarkus | Notes |
|---|---|---|
| `grails-app/domain/*.groovy` class, implicit GORM entity | `@Entity` Java/Kotlin class (Jakarta Persistence) | GORM entities are active-record by convention (`Foo.get(1)`, `foo.save()`); JPA entities are not — this is a paradigm change, not a rename. |
| `static constraints = { name blank: false, size: 1..255 }` | Jakarta Bean Validation annotations: `@NotBlank`, `@Size(min=1, max=255)` on fields | Constraint DSL has no annotation-for-annotation equivalent; each constraint block needs manual translation, and constraint *semantics* should be verified (e.g. Grails `blank: false` vs `@NotBlank` null-handling can differ). **[Verify]** |
| `static mapping = { table 'foo' ... }` | `@Table(name = "foo")`, `@Column(...)` | |
| `hasMany = [items: Item]` / `belongsTo = Parent` | `@OneToMany(mappedBy = "...")` / `@ManyToOne` with explicit `mappedBy` | GORM auto-manages the bidirectional link and cascade rules implicitly; JPA requires the mapping (and cascade behavior) to be made explicit. Silently omitting `mappedBy` or cascade type is a common migration defect — call it out in code review. |
| Dynamic finders: `Foo.findByName(x)`, `Foo.findAllByStatusAndActive(s, true)` | Panache repository method / explicit JPQL query, or Spring-Data-style derived query if using Panache repository conventions | No 1:1 mapping — each dynamic finder call site must be located and rewritten individually. This is usually the single largest line-item in Grails migration effort; budget for a full grep of finder usage before estimating. |
| Criteria API / `where { }` queries | JPQL, Criteria API (`jakarta.persistence.criteria`), or Panache query strings | |
| `foo.save(flush: true)` | `entityManager.persist(foo)` (flush governed by transaction boundary, not an explicit flag) | The implicit flush-on-save convenience does not exist — transaction/flush timing must be understood, not assumed identical. |
| GORM validation errors (`foo.errors`) | Jakarta Bean Validation `ConstraintViolationException` / `Set<ConstraintViolation<T>>` | Different error-collection shape — any code that inspects `.errors.allErrors` needs rewriting, not just recompiling. |

## 2. Controllers

| Grails | Quarkus | Notes |
|---|---|---|
| `grails-app/controllers/.../FooController.groovy`, action = closure or method, implicit `params`/`request`/`response` | `@Path` JAX-RS resource class, explicit method parameters (`@PathParam`, `@QueryParam`, method body param) | Grails controller actions rely on convention (method name → URL mapping, implicit `params` map) — there is no direct annotation equivalent; each action becomes an explicit JAX-RS method. |
| Implicit `render` (JSON, view, text) | explicit return type + `@Produces(MediaType.APPLICATION_JSON)`, or `RestResponse<T>` | |
| `UrlMappings.groovy` | `@Path` values on each resource class/method | Centralized routing config becomes distributed across resource classes — flag this as an intentional structural change in the migration report, not a defect. |
| Command objects (data binding + validation) | DTOs with Jakarta Bean Validation + `@Valid` | |
| Grails interceptors (`grails-app/controllers/.../FooInterceptor.groovy`) | `ContainerRequestFilter`/`ContainerResponseFilter` (JAX-RS), or CDI interceptor | |

## 3. Services

| Grails | Quarkus | Notes |
|---|---|---|
| `grails-app/services/.../FooService.groovy` — **transactional by default** | `@ApplicationScoped` CDI bean with **explicit** `@Transactional` | This is a correctness trap, not just a style change: Grails services are `@Transactional` implicitly; a Quarkus CDI bean is not. Every migrated service method that needs a transaction must get an explicit annotation — silently dropping this is a behavior change, not a neutral migration. |
| Service injection via property name (Grails autowiring by convention) | `@Inject` (constructor) | |

## 4. Scheduled jobs

| Grails | Quarkus | Notes |
|---|---|---|
| `grails-app/jobs/.../FooJob.groovy` (Quartz2 plugin, `execute()` method) | `@Scheduled` method (`io.quarkus.scheduler.Scheduled`) | If the Quartz job relies on clustering/misfire-handling semantics from the `quartz2` plugin, verify Quarkus Scheduler's clustering story covers the same need — it's not a drop-in Quartz replacement by default. **[Verify]** |

## 5. Configuration

| Grails | Quarkus | Notes |
|---|---|---|
| `grails-app/conf/application.yml` with `environments: { development: {...}, production: {...} }` block | `application.properties` with `%dev.`/`%prod.` prefixes | |
| `Config.groovy` (legacy) / `application.groovy` | `application.properties` | If the app still has a legacy `Config.groovy`, that's itself a signal of an old Grails version — factor into Phase 2 effort estimate. |

## 6. Views (if server-rendered, not pure API)

| Grails | Quarkus | Notes |
|---|---|---|
| GSP (`.gsp`) views | Qute templating engine (`quarkus-qute`), or drop server-rendered views entirely if the target architecture is API-only | Evaluate whether views are still needed post-migration before investing in a GSP→Qute rewrite — many Grails-to-Quarkus migrations are simultaneously API-extraction efforts. |

## 7. Plugins

Grails plugins have **no general mapping** — each one is a separate assessment (per Phase 2:
"perform a separate assessment covering... Grails plugins"). Common categories and what to check:

| Plugin category | What to check when migrating |
|---|---|
| Security (`spring-security-core` plugin) | Usually thin wrapper over Spring Security underneath — map via `spring-to-quarkus-mapping.md` §4, but verify the plugin's role/permission model translates cleanly. |
| Quartz (`quartz2`) | See §4 above. |
| REST/JSON marshalling (custom marshallers) | Rewrite as Jackson `@JsonSerialize`/`@JsonDeserialize` or JSON-B equivalents — Grails marshaller DSL has no direct port. |
| Any plugin with no maintained JVM/Jakarta equivalent | Flag as a migration exception (Phase 2, "Define Migration Exceptions") with an explicit owner and review date — don't leave it as a silent gap. |

## Exit criteria specific to Grails migration

- Native-image GO/NO-GO spike completed and its result documented (drives effort estimate for
  everything else).
- Every dynamic finder call site located and rewritten (not just compiled — GORM's dynamic finders
  fail at runtime, not compile time, if missed).
- Every migrated service method's transaction boundary explicitly verified — Grails' implicit
  `@Transactional` default is the single most common source of silent behavior change in this
  migration path.
- Plugin-by-plugin decision recorded (migrate / replace / exception) — no plugin left unaddressed.
