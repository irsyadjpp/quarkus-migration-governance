# Spring Boot / Spring Framework → Quarkus Mapping

> Execution reference for Phase 3 (Framework & Code Migration). This is annotation/API-level
> detail — if it conflicts with `quarkus-code-standard.md` (the ongoing code-style rulebook),
> that conflict needs to be resolved explicitly, not silently overridden by whichever file was
> read last. Confidence: mappings below are [Certain] for stable, widely-used APIs as of
> Quarkus 3.x; anything marked **[Verify]** is more version-sensitive — confirm against Context7
> or the official Quarkus guide for the target Quarkus version before treating it as binding.

## 0. Mandatory items beyond annotations

Annotation swaps alone do not produce a running Quarkus app. These are easy to forget:

- **BOM + extensions** (section 1) — Spring Boot starters have no 1:1 jar-for-jar equivalent;
  Quarkus needs the matching *extension* added via `quarkus-maven-plugin`/`quarkus:add-extension`,
  not just a raw dependency.
- **Connection pool**: Spring Boot defaults to HikariCP → Quarkus defaults to **Agroal**. If the
  app tunes Hikari-specific properties (`spring.datasource.hikari.*`), those need re-mapping to
  `quarkus.datasource.jdbc.*`, not a like-for-like property rename.
- **`application.yml`/`.properties` conversion** (section 9) — property *names* change, not just
  the file format.
- **Native-image reflection config** — any reflection-based library (custom Jackson modules,
  dynamic proxies, some mapping libraries) needs `reflection-config.json` or
  `@RegisterForReflection` if native image is a target. Spring apps commonly do this without
  realizing it; check before assuming compile success under native == correctness.
- **Test framework swap** (section 10) — `@SpringBootTest` context loading has no direct
  equivalent; Quarkus test lifecycle (`@QuarkusTest`) behaves differently enough that a
  line-for-line annotation swap usually does not produce a passing test.

## 1. Dependency Injection: Spring → CDI

| Spring | Quarkus / CDI | Notes |
|---|---|---|
| `@Component` | `@ApplicationScoped` | CDI has no generic "@Component" — a scope must be chosen explicitly. |
| `@Service` | `@ApplicationScoped` | |
| `@Repository` | `@ApplicationScoped` (or a Panache repository class) | |
| `@Autowired` (field) | `@Inject` (constructor) | Prefer constructor injection — matches your existing code-standard preference; field injection works via `@Inject` but should be avoided. |
| `@Autowired` (constructor, implicit) | no annotation needed if there is exactly one constructor (ArC infers it); use `@Inject` if multiple constructors exist | [Verify] |
| `@Qualifier("x")` | `@Named("x")` or a custom `@Qualifier`-annotated interface | |
| `@Primary` | `@Priority` + `@Alternative`, or Quarkus's `@DefaultBean` (`io.quarkus.arc.DefaultBean`) | [Verify] — pick one convention and document it; the two are not interchangeable. |
| `@Value("${app.foo}")` | `@ConfigProperty(name = "app.foo")` | MicroProfile Config. |
| `@ConfigurationProperties(prefix="app")` | `@ConfigMapping(prefix = "app")` on an interface | Immutable, interface-based — different shape than Spring's mutable POJO binding. |
| `@Bean` in `@Configuration` | `@Produces` method inside an `@ApplicationScoped`/`@Singleton` producer class | |
| `@PostConstruct` / `@PreDestroy` | same annotations (Jakarta, unchanged) | No migration action needed. |
| `@Scope("singleton")` | `@Singleton` (no proxy) or `@ApplicationScoped` (proxied) — pick based on whether proxying matters | [Verify] semantics differ subtly from Spring singleton. |
| `@Scope("prototype")` | `@Dependent` | |
| `@Lazy` | Quarkus is build-time-oriented; most beans are already fast to construct. Re-evaluate whether laziness is still needed rather than translating literally. | [Verify] |
| `@Profile("dev")` | `%dev.` config-key prefix, or `@IfBuildProfile("dev")` | Quarkus profiles are partly build-time, partly runtime — don't assume 1:1 with Spring's runtime-only profiles. |
| `@ConditionalOnProperty` | `@IfBuildProperty` / `@UnlessBuildProperty` | Build-time conditional, not runtime — this is a real behavioral difference, not just a rename. |
| `@EventListener` | `@Observes` (CDI events) on a method parameter | |
| `ApplicationEventPublisher.publishEvent()` | `Event<T>` injected, then `.fire(payload)` | |

## 2. Web / REST: Spring MVC → Quarkus REST (RESTEasy Reactive)

| Spring | Quarkus | Notes |
|---|---|---|
| `@RestController` | plain class annotated `@Path("/...")` | No controller-stereotype annotation exists; it's a JAX-RS resource class. |
| `@RequestMapping("/api")` | `@Path("/api")` | |
| `@GetMapping` / `@PostMapping` / `@PutMapping` / `@DeleteMapping` / `@PatchMapping` | `@GET` / `@POST` / `@PUT` / `@DELETE` / `@PATCH` | |
| `@PathVariable` | `@PathParam` | |
| `@RequestParam` | `@QueryParam` | |
| `@RequestBody` | no annotation — method parameter is the body by convention | |
| `@ResponseBody` | no annotation — resource methods return the body directly | |
| `@RequestHeader` | `@HeaderParam` | |
| `ResponseEntity<T>` | `RestResponse<T>` (Quarkus REST) or `jakarta.ws.rs.core.Response` | |
| `@ControllerAdvice` + `@ExceptionHandler` | `@Provider` class implementing `ExceptionMapper<T>` | Structurally different — one mapper per exception type, not one advice class with multiple handler methods. |
| `@Valid` | `@Valid` (same, Jakarta Bean Validation) | No change. |
| `HttpServletRequest`/`HttpServletResponse` | `@Context UriInfo`, `@Context HttpHeaders`, or reactive routing context | Servlet API assumptions (blocking I/O model) don't carry over 1:1 to reactive resources. |
| `OncePerRequestFilter` | `ContainerRequestFilter`/`ContainerResponseFilter` (JAX-RS), or `io.quarkus.vertx.http.runtime.filters.Filter` for Vert.x-level filtering | |
| `@CrossOrigin` | `quarkus.http.cors.*` properties in `application.properties` | Config-driven, not annotation-driven. |

## 3. Persistence: Spring Data JPA → Hibernate ORM / Panache

| Spring | Quarkus | Notes |
|---|---|---|
| `@Entity` | `@Entity` (same, Jakarta Persistence) | No change. |
| `JpaRepository<T, ID>` | `PanacheRepository<T>` **or** plain `EntityManager`-based repository | Your org preference: repository pattern with `@Getter/@Setter` entities, not active-record `PanacheEntity` — keep that consistent here. |
| `@Query("JPQL")` | Panache `find("field = ?1", value)` string-query style, or JPQL via `EntityManager.createQuery` | Not annotation-based in Panache; a structural rewrite, not a swap. |
| `@Transactional` (Spring) | `@Transactional` (`jakarta.transaction.Transactional`) | Same annotation *name*, different package and JTA-based semantics underneath — don't assume identical propagation edge cases without checking. |
| `@GeneratedValue(strategy = GenerationType.IDENTITY)` | `GenerationType.SEQUENCE` | Documented org standard — IDENTITY is a known migration-risk pattern to flag during review, not silently keep. |
| `@Modifying` + `@Query` | Panache `update("...")`/`delete("...")`, or `EntityManager.createQuery(...).executeUpdate()` | |
| Spring Data `Pageable`/`Page<T>` | Panache `Page` (`io.quarkus.panache.common.Page`) via `.page()` | |
| `@EnableJpaRepositories` | not needed — Quarkus discovers repositories via CDI/Panache automatically | |
| `FetchType.LAZY` outside transaction | still a footgun in Quarkus exactly as in Spring — no lazy-loading-safety-net difference; verify transaction boundaries explicitly (Phase 4, Transaction Validation) | |
| H2 in tests | Testcontainers, or Quarkus Dev Services (auto-provisions a real DB container in dev/test with zero config) | Matches your existing Testcontainers-over-H2 preference; Dev Services is the Quarkus-native way to get the same effect with less config. |

## 4. Security: Spring Security → Quarkus Security / OIDC

| Spring | Quarkus | Notes |
|---|---|---|
| `@EnableWebSecurity` + `SecurityFilterChain` bean | `application.properties`: `quarkus.http.auth.*`, plus `quarkus-oidc` or `quarkus-security` extension | Config-first rather than a Java DSL bean. |
| `@PreAuthorize("hasRole('ADMIN')")` | `@RolesAllowed("ADMIN")` | |
| `@Secured({"ROLE_ADMIN"})` | `@RolesAllowed("ADMIN")` | Note: Spring's `ROLE_` prefix convention does not carry over — don't leave a stray `ROLE_` string in the migrated role name. |
| `UserDetailsService` | custom `SecurityIdentityAugmentor` or `IdentityProvider` (Quarkus Security SPI) | Structurally different extension point — this is a HIGH migration-risk item (see SRS "migration-sensitive requirements"). |
| `spring-security-oauth2-resource-server` (JWT) | `quarkus-oidc` or `quarkus-smallrye-jwt` extension | |
| `SecurityContextHolder.getContext().getAuthentication()` | `@Inject SecurityIdentity` | |
| `@AuthenticationPrincipal` | `securityIdentity.getPrincipal()` | |

## 5. Scheduling: Spring `@Scheduled` → Quarkus Scheduler

| Spring | Quarkus | Notes |
|---|---|---|
| `@Scheduled(cron = "0 0 * * * *")` | `@Scheduled(cron = "0 0 * * * ?")` (`io.quarkus.scheduler.Scheduled`) | Cron syntax is Quartz-style in both, but verify seconds/day-of-week field conventions match — don't assume identical parsing. **[Verify]** |
| `@Scheduled(fixedRate = 10000)` | `@Scheduled(every = "10s")` | Different attribute name and value format (duration string vs. millis long). |
| `@EnableScheduling` | not required — activates automatically once a `@Scheduled` method exists | |

## 6. Messaging: Spring Kafka → SmallRye Reactive Messaging

| Spring | Quarkus | Notes |
|---|---|---|
| `@KafkaListener(topics = "x")` | `@Incoming("channel-name")` | Channel name maps to topic via `application.properties` (`mp.messaging.incoming.channel-name.topic=x`), not directly in the annotation. |
| `KafkaTemplate.send(topic, payload)` | method returning payload/`Uni`/`Message<T>` annotated `@Outgoing("channel-name")`, or an injected `Emitter<T>` | |
| `@EnableKafka` | not required | |
| `ConsumerRecord<K,V>` | `Message<T>` (metadata access) or raw deserialized payload, depending on channel config | |
| Manual ack (`Acknowledgment.acknowledge()`) | `Message.ack()`, or configured via connector-level commit-strategy properties | This is a HIGH migration-risk item — acknowledgement semantics are configuration-driven and easy to get subtly wrong (Phase 4, Messaging Validation). |
| `SeekToCurrentErrorHandler` / retry templates | `@Incoming` + connector failure-strategy properties (e.g. `dead-letter-queue.topic`), or explicit `onFailure()` handling in the reactive pipeline | **[Verify]** — retry/DLQ configuration surface differs meaningfully; don't assume equivalent defaults. |

## 7. Transactions

| Spring | Quarkus | Notes |
|---|---|---|
| `org.springframework.transaction.annotation.Transactional` | `jakarta.transaction.Transactional` | Different package, JTA-based (Narayana) underneath — this is exactly the kind of "annotation swap ≠ identical semantics" case Phase 4 warns about. |
| `Propagation.REQUIRES_NEW` | `Transactional.TxType.REQUIRES_NEW` | |
| `@Transactional(readOnly = true)` | no direct equivalent flag — evaluate whether it's load-bearing (some Spring readOnly optimizations don't have a Quarkus counterpart) | **[Verify]** — flag as REQUIRES_CONFIRMATION in the SRS if the app relies on readOnly-triggered behavior. |
| `TransactionTemplate` (programmatic) | `QuarkusTransaction` (`io.quarkus.narayana.jta.QuarkusTransaction`) | |

## 8. Validation

| Spring | Quarkus | Notes |
|---|---|---|
| `jakarta.validation.constraints.*` (`@NotNull`, `@Size`, etc.) | same | No change — both use Hibernate Validator under Jakarta Bean Validation. |
| `@Valid` on controller param | `@Valid` on JAX-RS resource method param | No change. |

## 9. Configuration

| Spring | Quarkus | Notes |
|---|---|---|
| `application.yml`/`.properties` | `application.properties` (preferred) or YAML via the `quarkus-config-yaml` extension | Quarkus's own convention is `.properties`; YAML is supported, not default. |
| `spring.profiles.active=dev` | `%dev.` / `%test.` / `%prod.` key prefixes, or `-Dquarkus.profile=dev` | |
| `spring.datasource.hikari.*` | `quarkus.datasource.jdbc.*` (Agroal pool properties) | Pool implementation changed (Hikari → Agroal) — property names are not a rename, they're a different pool's config surface. |
| `Environment.getProperty("x")` | `ConfigProvider.getConfig().getValue("x", String.class)`, or `@ConfigProperty` injection | |

## 10. Testing

| Spring | Quarkus | Notes |
|---|---|---|
| `@SpringBootTest` | `@QuarkusTest` | Different context-loading model — don't assume a mechanical swap produces a passing test; CDI bean discovery in tests behaves differently. |
| `@MockBean` | `@InjectMock` (`quarkus-junit5-mockito`) | |
| `@WebMvcTest` + `MockMvc` | `@QuarkusTest` + RestAssured (`given().when().then()`) | |
| `TestRestTemplate` | RestAssured | |
| `@DataJpaTest` | `@QuarkusTest` + `@TestTransaction` | |

## 11. Observability / Actuator

| Spring | Quarkus | Notes |
|---|---|---|
| Spring Boot Actuator `/actuator/health` | `quarkus-smallrye-health` → `/q/health` (`/q/health/live`, `/q/health/ready`) | |
| Custom `HealthIndicator` | class implementing `HealthCheck`, annotated `@Readiness` or `@Liveness` | |
| Micrometer | `quarkus-micrometer` extension — Micrometer API itself is largely unchanged | |
| `/actuator/metrics` | `/q/metrics` | |

## 12. AOP

| Spring | Quarkus | Notes |
|---|---|---|
| `@Aspect` + `@Around` | CDI interceptor: `@Interceptor` + a custom `@InterceptorBinding` annotation | Structurally more verbose — no direct pointcut-expression equivalent. This is a HIGH-effort item if the app leans heavily on AOP; budget accordingly in Phase 2 effort estimation. |
| `@Transactional` as AOP-driven | handled natively by the built-in CDI transaction interceptor — no custom AOP needed for this specific case | |

## 13. Required extensions checklist (Maven)

Minimum extension set for a typical REST + JPA + Kafka + Security service — verify against the
actual dependency tree, don't add extensions speculatively:

- `quarkus-resteasy-reactive` (+ `-jackson` or `-jsonb` for serialization)
- `quarkus-hibernate-orm` (+ `-panache` if using Panache)
- `quarkus-jdbc-postgresql` (or the relevant DB driver extension)
- `quarkus-smallrye-reactive-messaging-kafka` (if Kafka is in scope)
- `quarkus-oidc` or `quarkus-security-jpa` (depending on the auth model)
- `quarkus-scheduler` (if `@Scheduled` is in scope)
- `quarkus-smallrye-health`
- `quarkus-micrometer` (+ `-registry-prometheus` if metrics are scraped)
- `quarkus-junit5` + `quarkus-junit5-mockito` (test scope)
- `quarkus-arc` is transitively required by nearly everything above — usually don't need to add it explicitly.

Cross-check this list against Context7 or the Quarkus BOM for the target Quarkus version — extension
artifact IDs have changed across major Quarkus versions in the past.
