# Java / Spring / Hibernate → .NET / ASP.NET Core / EF Core Cheatsheet

Fifty+ concept translations from the Java ecosystem to this codebase, organized by layer.

---

## Language Features (C# vs Java)

| Java | C# (in this codebase) | Example from `src/` |
|------|----------------------|-------------------|
| `record Point(int x, int y)` | `record Point(int X, int Y)` | `Features/Articles/Details.cs:10` — `record Query(string Slug) : IRequest<ArticleEnvelope>` |
| `record` with body | `record` with `init` properties | `Features/Users/Login.cs:18` — `public class UserData { public string? Email { get; init; } ... }` |
| `Optional<T>` | `T?` (nullable reference types) | `Domain/Article.cs:14` — `public string? Slug { get; set; }` |
| `var` (Java 10+) | `var` | `Features/Articles/Create.cs:52` — `var author = await context.Persons.FirstAsync(...)` |
| `String.format()` | `string interpolation` `$"{x}"` | Common pattern in handler code |
| `List.of(...)` | `[.. collection]` spread | `Domain/Article.cs:34` — `[.. ArticleTags.Where(...).Select(...)]` |
| `@Override` | `override` (required) | `Features/Articles/Create.cs:41` — `public async Task<ArticleEnvelope> Handle(...)` |
| `interface` | `interface` | `Infrastructure/ICurrentUserAccessor.cs:3` — `public interface ICurrentUserAccessor` |
| `abstract class` | `abstract class` | Not used in this project — Favor composition over inheritance |
| `static` methods | `static` methods | `Infrastructure/Slug.cs:8` — `public static string? GenerateSlug(this string? phrase)` |
| `enum` | `enum` | Not used — uses `HttpStatusCode` enum from framework |
| `@Data` (Lombok) | Primary constructors (C# 12) | `Features/Articles/Create.cs:35` — `public class Handler(ConduitContext context, ...)` |

---

## Build & Project Configuration

| Java | .NET | File |
|------|------|------|
| `pom.xml` / `build.gradle` | `.csproj` | `src/Conduit/Conduit.csproj` |
| `@SpringBootApplication` | `Program.cs` + `builder.Build()` | `src/Conduit/Program.cs` |
| `application.properties` | `appsettings.json` (or env vars in Program.cs) | `src/Conduit/Program.cs:8` — `var defaultDatabaseConnectionString = "Filename=realworld.db"` |
| `@Profile("dev")` | `appsettings.Development.json` | Not present in this project (uses env vars) |
| Maven wrapper (`mvnw`) | `build.sh` / `build.ps1` | `build.sh` + `build.ps1` |
| `mvn clean compile` | `dotnet build` | `global.json` defines SDK version |
| Maven/Gradle dependency | NuGet package | `Conduit.csproj` lists `<PackageReference Include="MediatR" />` |
| `Directory.Build.props` | Central package management | `Directory.Packages.props` — all version numbers in one place |
| JUnit / TestNG | xUnit | `tests/Conduit.IntegrationTests/` |

---

## DI & Configuration (Spring ↔ .NET)

| Spring | .NET in this project | Location |
|--------|---------------------|----------|
| `@Autowired` | Primary constructor injection | Every Handler class in `Features/` |
| `@ComponentScan` | `AddMediatR(cfg => cfg.RegisterServicesFromAssembly(...))` | `ServicesExtensions.cs:24` |
| `@Configuration` class | `ServicesExtensions` extension methods | `ServicesExtensions.cs:22` — `public static void AddConduit(this IServiceCollection services)` |
| `@Scope("prototype")` | `AddTransient` | `ServicesExtensions.cs:32` — `services.AddTransient(typeof(IPipelineBehavior<,>), typeof(ValidationPipelineBehavior<,>))` |
| `@Scope("request")` | `AddScoped` | `ServicesExtensions.cs:48` — `services.AddScoped<IPasswordHasher, PasswordHasher>()` |
| `@Scope("singleton")` | `AddSingleton` | `ServicesExtensions.cs:54` — `services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>()` |
| `@Value("${key}")` | `builder.Configuration["Key"]` | `Program.cs` reads env vars for DB provider/connection |
| `@Qualifier("beanName")` | Inject by type (no qualifier needed) | Named services rarely used |
| `@ConditionalOnProperty` | Manual if/else in registration | `Program.cs:17` — `if (databaseProvider == "sqlite") ... UseSqlite()` |

---

## HTTP / Controllers (Spring MVC ↔ ASP.NET Core)

| Spring | .NET | Example |
|--------|------|---------|
| `@RestController` | `class X : Controller` | `Features/Articles/ArticlesController.cs:7` |
| `@RequestMapping("/articles")` | `[Route("articles")]` | `Features/Articles/ArticlesController.cs:6` |
| `@GetMapping("/{slug}")` | `[HttpGet("{slug}")]` | `Features/Articles/ArticlesController.cs:27` |
| `@PostMapping` | `[HttpPost]` | `Features/Articles/ArticlesController.cs:31` |
| `@PutMapping("/{slug}")` | `[HttpPut("{slug}")]` | `Features/Articles/ArticlesController.cs:36` |
| `@DeleteMapping("/{slug}")` | `[HttpDelete("{slug}")]` | `Features/Articles/ArticlesController.cs:41` |
| `@RequestBody` | `[FromBody]` | `Features/Articles/ArticlesController.cs:33` |
| `@RequestParam` | `[FromQuery]` | `Features/Articles/ArticlesController.cs:15` |
| `@PathVariable` | Method parameter with same name (or `[FromRoute]`) | `Features/Articles/ArticlesController.cs:28` — `string slug` |
| `@Valid @Validated` | `[ApiController]` (auto `ModelState` check) + FluentValidation | `Infrastructure/ValidatorActionFilter.cs` |
| `ResponseEntity<T>` | `Task<T>` (framework serializes) | `Features/Articles/ArticlesController.cs:14` — `Task<ArticlesEnvelope>` |
| `@PreAuthorize("isAuthenticated()")` | `[Authorize]` | `Features/Articles/ArticlesController.cs:32` |
| `AuthenticationPrincipal` | `ICurrentUserAccessor.GetCurrentUsername()` | `Features/Articles/Create.cs:37` |

---

## CQRS & MediatR (Service Layer ↔ MediatR)

| Spring / Plain Java | .NET (MediatR) | Example |
|--------------------|----------------|---------|
| `public class CreateArticleCommand` | `public record Command(...) : IRequest<ArticleEnvelope>` | `Features/Articles/Create.cs:17` |
| `@Service class CreateArticleHandler` | `public class Handler(...) : IRequestHandler<Command, ArticleEnvelope>` | `Features/Articles/Create.cs:35` |
| `CommandBus.send(command)` | `mediator.Send(command)` | `Features/Articles/ArticlesController.cs:34` |
| `@Transactional` | `DBContextTransactionPipelineBehavior` | `Infrastructure/DBContextTransactionPipelineBehavior.cs` |
| `Validator.validate(command)` | `ValidationPipelineBehavior` + `AbstractValidator<Command>` | `Infrastructure/ValidationPipelineBehavior.cs` |
| Service layer `@Service` | Each `Handler` class in its feature file | Every file in `Features/*/` |
| `ApplicationEventPublisher.publishEvent()` | `mediator.Publish(notification)` | Not used in this project (commands only) |

---

## Entity Framework Core (Hibernate/JPA ↔ EF Core)

| Hibernate / JPA | EF Core | Example |
|-----------------|---------|---------|
| `@Entity` | Plain POCO class | `Domain/Article.cs:9` — `public class Article` |
| `@Id @GeneratedValue` | Convention: `{ClassName}Id` | `Domain/Article.cs:12` — `public int ArticleId { get; init; }` |
| `@Table(name = "Articles")` | Convention: `Articles` (DbSet property name) | `Infrastructure/ConduitContext.cs:12` — `public DbSet<Article> Articles` |
| `@Column(name = "slug")` | Convention: property name `Slug` → column `Slug` | `Domain/Article.cs:14` — `public string? Slug` |
| `@Transient` | `[NotMapped]` | `Domain/Article.cs:27` — `[NotMapped] public bool Favorited => ...` |
| `@ManyToOne` | Navigation property `Person? Author` | `Domain/Article.cs:22` — `public Person? Author { get; init; }` |
| `@OneToMany(mappedBy = "article")` | `List<Comment> Comments` | `Domain/Article.cs:24` — `public List<Comment> Comments { get; init; }` |
| `@ManyToMany` | Explicit join entity (`ArticleTag`) | `Domain/ArticleTag.cs` |
| `@JoinTable` | `ArticleTag` entity with `HasKey(t => new { t.ArticleId, t.TagId })` | `Infrastructure/ConduitContext.cs:22` |
| `SessionFactory` | `DbContextOptions` | Configured in `Program.cs:16` |
| `EntityManager` / `Session` | `ConduitContext` (injected) | `Infrastructure/ConduitContext.cs:8` |
| `session.save(entity)` | `context.Articles.AddAsync(article)` | `Features/Articles/Create.cs:76` |
| `session.createQuery(hql)` | `context.Articles.Where(x => x.Slug == slug)` | `Features/Articles/Details.cs:37` |
| `query.getResultList()` | `.ToListAsync()` | `Features/Articles/List.cs:68` |
| `query.uniqueResult()` | `.FirstOrDefaultAsync()` | `Features/Articles/Details.cs:37` |
| `query.setMaxResults(n)` | `.Take(n)` | `Features/Articles/List.cs:67` |
| `query.setFirstResult(n)` | `.Skip(n)` | `Features/Articles/List.cs:66` |
| Criteria API `Predicate` chaining | LINQ `.Where()` chaining | `Features/Articles/List.cs:38-58` |
| `JOIN FETCH` | `.Include(x => x.Author)` | `Features/Articles/ArticleExtensions.cs:8` |
| HQL `SELECT new DTO(...)` | `.Select(x => new DTO(...))` or AutoMapper | `Features/Users/Create.cs:81` — `mapper.Map<Person, User>(person)` |
| `@QueryHints(@QueryHint(name = "org.hibernate.readOnly", value = "true"))` | `.AsNoTracking()` | `Features/Articles/ArticleExtensions.cs:11` |
| `ddl-auto: create` | `.Database.EnsureCreated()` | `Program.cs:50` |
| Flyway / Liquibase migrations | `dotnet ef migrations add` | Not used (uses `EnsureCreated` for dev) |

---

## LINQ ↔ Java Streams / HQL

| Java | C# LINQ | Generates SQL |
|------|---------|---------------|
| `.stream().filter(p -> p.getSlug().equals(slug))` | `.Where(x => x.Slug == slug)` | `WHERE "a"."Slug" = @p0` |
| `.stream().sorted(Comparator.comparing(Article::getCreatedAt).reversed())` | `.OrderByDescending(x => x.CreatedAt)` | `ORDER BY "a"."CreatedAt" DESC` |
| `.stream().skip(10).limit(20)` | `.Skip(10).Take(20)` | `LIMIT @p0 OFFSET @p1` |
| `.stream().map(Article::getTitle).collect(Collectors.toList())` | `articles.Select(x => x.Title).ToList()` | `SELECT "a"."Title"` |
| `.stream().anyMatch(a -> a.getSlug().equals(slug))` | `.AnyAsync(x => x.Slug == slug)` | `SELECT CASE WHEN EXISTS(...) THEN 1 ELSE 0 END` |
| `.stream().findFirst()` | `.FirstOrDefaultAsync(...)` | `SELECT ... LIMIT 1` |
| N/A (HQL: `from Article a join fetch a.author`) | `.Include(x => x.Author)` | `LEFT JOIN "Persons" AS "p" ON ...` |

---

## Validation

| Jakarta Validation (javax.validation) | FluentValidation | Example |
|---------------------------------------|------------------|---------|
| `@NotNull` | `.NotNull()` | `Features/Articles/Create.cs:15` |
| `@NotEmpty` | `.NotEmpty()` | `Features/Articles/Create.cs:15` |
| `@Size(min = 1, max = 100)` | `.MinimumLength(1).MaximumLength(100)` | Not used in this project |
| `@Email` | `.EmailAddress()` | Not used in this project |
| `@Valid` (nested) | `.SetValidator(new InnerValidator())` | `Features/Articles/Create.cs:31` |
| `@Pattern(regexp = "...")` | `.Matches("...")` | Not used in this project |
| Custom constraint annotation | `.Must(predicate)` or custom `PropertyValidator` | Not used in this project |

---

## Security

| Spring Security | .NET in this project | Location |
|----------------|---------------------|----------|
| `BCryptPasswordEncoder` | `IPasswordHasher` + `PasswordHasher` (HMACSHA512) | `Infrastructure/Security/PasswordHasher.cs` |
| `UsernamePasswordAuthenticationToken` | JWT `ClaimsPrincipal` | Created by `JwtBearerMiddleware` |
| `SecurityContextHolder.getContext().getAuthentication()` | `ICurrentUserAccessor.GetCurrentUsername()` | `Infrastructure/CurrentUserAccessor.cs` |
| `jjwt` / `io.jsonwebtoken` | `System.IdentityModel.Tokens.Jwt` | `Infrastructure/Security/JwtTokenGenerator.cs` |
| `HttpSecurity.authorizeHttpRequests()` | `[Authorize]` attribute | `Features/User/UserController.cs:12` |
| `.antMatchers("/api/**").permitAll()` | No `[Authorize]` on public endpoints | `Features/Users/UsersController.cs` (no auth on login/register) |
| `JwtTokenFilter` (custom OncePerRequestFilter) | `AddJwtBearer()` with `OnMessageReceived` event | `ServicesExtensions.cs:79` |
| `@PreAuthorize("hasRole('ADMIN')")` | `[Authorize(Roles = "Admin")]` | Not used (simple auth only) |

---

## Middleware / Filters

| Spring | .NET | Location |
|--------|------|----------|
| `javax.servlet.Filter` | Middleware (`app.Use*`) | `Program.cs` |
| `HandlerInterceptor` | Middleware | `Program.cs` |
| `@ControllerAdvice` + `@ExceptionHandler` | `ErrorHandlingMiddleware` | `Infrastructure/Errors/ErrorHandlingMiddleware.cs` |
| `ResponseEntityExceptionHandler` | `RestException` + middleware catch | `Infrastructure/Errors/RestException.cs` |
| `CorsFilter` / `@CrossOrigin` | `app.UseCors()` | `Program.cs:28` |
| `MethodValidationPostProcessor` | `ValidationPipelineBehavior` | `Infrastructure/ValidationPipelineBehavior.cs` |

---

## Async / Concurrency

| Java | C# | Notes |
|------|----|-------|
| `CompletableFuture<T>` | `Task<T>` | `Features/Articles/Create.cs:44` — `async Task<ArticleEnvelope> Handle(...)` |
| `Mono<T>` / `Flux<T>` (WebFlux) | `Task<T>` / `IAsyncEnumerable<T>` | This project uses MVC (not minimal API or WebFlux equivalent) |
| `@Async` | `async` keyword (always available) | No extra annotation needed |
| `Thread.sleep(1000)` | `await Task.Delay(1000)` | |
| `ExecutorService` | `Task.Run()` / `Parallel.ForEachAsync()` | Not used in this project |
| `CompletableFuture.allOf(...)` | `Task.WhenAll(...)` | |

---

## Testing

| Java | .NET | 
|------|------|
| JUnit 5 | xUnit |
| Mockito | Moq / NSubstitute (not used here — uses InMemory EF) |
| `@SpringBootTest` | `WebApplicationFactory<T>` |
| `@DataJpaTest` | InMemory EF Core `UseInMemoryDatabase()` |
| `@WebMvcTest` | Integration tests via `WebApplicationFactory` |
| Testcontainers | Testcontainers.NET |
| AssertJ | FluentAssertions |

---

## Key Architectural Differences

| Aspect | Java / Spring | .NET / ASP.NET Core |
|--------|--------------|-------------------|
| **DI container** | Spring IoC (third-party) | Built-in (`IServiceCollection`) |
| **Validation** | Annotations on model + `@Valid` | FluentValidation (separate classes) |
| **ORM** | Hibernate requires XML/annotations | EF Core convention-over-configuration |
| **Migrations** | Flyway/Liquibase (separate tool) | `dotnet ef migrations` (CLI tool) |
| **Build** | Maven/Gradle (XML/Groovy/Kotlin) | MSBuild (`.csproj` XML or SDK-style) |
| **Package management** | Maven Central | NuGet.org |
| **Query language** | JPQL/HQL (string-based) | LINQ (type-safe, compile-time checked) |
| **Config** | `application.properties` / YAML | `appsettings.json` / env vars / CLI args |
| **Logging** | Logback / Log4j | `ILogger<T>` (built-in abstraction) |
| **Serialization** | Jackson | `System.Text.Json` (built-in) |

---

**← [Previous: API Endpoint Map](./api-endpoint-map.md)** • **[Next: Architecture Decisions →](./architecture-decisions.md)**
