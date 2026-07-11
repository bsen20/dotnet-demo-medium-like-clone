# Architecture Decision Records (ADR)

This document explains why each major library and pattern was chosen in this codebase, the alternatives considered, and the trade-offs involved.

---

## ADR-1: MediatR for CQRS

**Status:** Accepted

**Context:** We need to decouple controllers from business logic and provide a clean pipeline for cross-cutting concerns (validation, transactions, logging).

**Decision:** Use [MediatR](https://github.com/jbogard/MediatR) as an in-process message bus. Every controller action creates a Command or Query record and passes it to `IMediator.Send()`.

**Alternatives Considered:**

| Approach | Pros | Cons |
|----------|------|------|
| **Direct Service Injection** (e.g., `IArticleService`) | Simple, no library needed | Controllers become fat, cross-cutting concerns scattered, no pipeline |
| **MediatR** | Pipeline behaviors, thin controllers, single responsibility | Extra indirection, more files/classes |
| **Brighter** (command processor) | Async pipelines, external bus support | Heavier, overkill for a single-process app |

**Consequences:**
- Controllers are 3-10 lines each (just route + `mediator.Send()`).
- Cross-cutting concerns are centralized in `IPipelineBehavior` implementations.
- New developers need to understand the "send message → handle" pattern.
- Handlers are trivially unit-testable (no HTTP context needed).

**Reference:** [Jimmy Bogard — Thin Controllers with CQRS and MediatR](https://codeopinion.com/thin-controllers-cqrs-mediatr/)

---

## ADR-2: FluentValidation over Data Annotations

**Status:** Accepted

**Context:** We need to validate incoming Commands/Queries before they reach business logic.

**Decision:** Use [FluentValidation](https://github.com/JeremySkinner/FluentValidation) with a MediatR pipeline behavior (`ValidationPipelineBehavior`) that automatically discovers and runs validators.

**Alternatives Considered:**

| Approach | Pros | Cons |
|----------|------|------|
| **Data Annotations** (`[Required]`, `[StringLength]`) | Simple for trivial rules, framework built-in | Mixes validation concerns into models, no nested validation, no conditional rules, can't reuse across models |
| **FluentValidation** | Clean separation, nested/conditional rules, reusable validators, integrates with DI | Requires a separate class per model, another library dependency |
| **Custom `IValidatableObject`** | Framework built-in | Limited expressiveness, no DI in validation, messy with multiple rules |

**Consequences:**
- Validation rules live in dedicated classes next to their Command/Query.
- The `ValidationPipelineBehavior` ensures validation runs automatically before every handler — you can't forget to call it.
- Validators are auto-discovered via `AddValidatorsFromAssemblyContaining<>()`.
- Two-layer validation: `ValidatorActionFilter` catches model-binding errors (422), `ValidationPipelineBehavior` catches business-rule errors (400).

---

## ADR-3: AutoMapper for Entity → DTO Mapping

**Status:** Accepted

**Context:** Domain entities (`Person`) must be mapped to API-facing DTOs (`User`, `Profile`) that omit sensitive fields (Hash, Salt) and add computed fields (Token).

**Decision:** Use [AutoMapper](https://automapper.org) with explicit `Profile` classes.

**Alternatives Considered:**

| Approach | Pros | Cons |
|----------|------|------|
| **Manual mapping** (property by property) | Zero dependencies, full control | Verbose, repetitive, error-prone with large entities |
| **AutoMapper** | Convention-based, declarative, easy to refactor | "Magic" — implicit behavior can be surprising, debugging is harder |
| **Mapster** | Faster than AutoMapper | Smaller community, less documentation |
| **Records with mapping constructors** | Type-safe, no library needed | Verbose for 10+ properties, need to update constructor when entity changes |

**Why AutoMapper won:**
- The mapping is trivial (`Person → User` skips `Hash`/`Salt`, `Person → Profile` adds `IsFollowed`).
- `MemberList.None` keeps the profiles minimal.
- AutoMapper scans the assembly for `Profile` classes — zero registration boilerplate.

**Consequences:**
- Mappers are next to their feature (`Features/Users/MappingProfile.cs`).
- Properties like `Token` and `IsFollowed` are set manually after the map (they are computed, not mapped).
- Debugging mapping bugs requires checking the `Profile` configuration.

---

## ADR-4: Entity Framework Core over Dapper

**Status:** Accepted

**Context:** We need a data access layer that supports complex object graphs (Article → Author + Tags + Favorites + Comments).

**Decision:** Use [Entity Framework Core](https://docs.microsoft.com/ef/core/) with eager loading (`Include`/`ThenInclude`).

**Alternatives Considered:**

| Approach | Pros | Cons |
|----------|------|------|
| **Dapper** | Blazing fast, full SQL control, no magic | Manual mapping of object graphs, no change tracking, more code for CRUD |
| **EF Core** | LINQ (type-safe SQL), change tracking, migrations, navigation properties | Slower for bulk operations, "magic" SQL generation, heavier |
| **NHibernate** | Mature, full-featured ORM | Complex configuration, lazy-loading N+1 traps, less .NET Core-friendly |

**Why EF Core won:**
- The domain model has deep object graphs (Article has Comments, Tags, Favorites, Author).
- EF Core's `.Include()` eagerly loads everything in one query — no N+1 problem.
- LINQ provides compile-time safety that Dapper's raw SQL cannot match.
- Change tracking simplifies the Edit flow (modify properties, call `SaveChangesAsync`).

**Consequences:**
- All queries use `.AsNoTracking()` for read performance (no change tracking needed for reads).
- The `GetAllData()` extension method prevents repeating `.Include()` chains.
- SQLite is used for development; swapping to SQL Server is a one-line change.
- `EnsureCreated()` is used for dev; production should use EF Core migrations.

---

## ADR-5: SQLite for Development

**Status:** Accepted

**Context:** We need a zero-install database for development and CI.

**Decision:** Use SQLite as the default provider, with SQL Server as a supported alternative.

```csharp
if (databaseProvider == "sqlite")
    options.UseSqlite(connectionString);
else if (databaseProvider == "sqlserver")
    options.UseSqlServer(connectionString);
```

**Alternatives Considered:**

| Approach | Pros | Cons |
|----------|------|------|
| **SQLite** | Zero install, file-based, fast for dev | No concurrency, limited features (no migrations in free tier features) |
| **InMemory** (EF Core) | Fastest for tests, no file I/O | Data lost on restart, different SQL dialect from production |
| **SQL Server LocalDB** | Same as production | Windows-only, requires SQL Server installation |
| **SQL Server container** | Same as production | Requires Docker, slower startup |

**Why SQLite won:**
- `realworld.db` is a single file — no server process, no Docker.
- The project is a demo/learning resource — frictionless setup matters.
- The provider abstraction means swapping to SQL Server for production requires changing one string.

**Consequences:**
- SQLite does not support `EnsureCreated()` with all EF Core features (no schema migrations).
- The `_currentTransaction` code in `ConduitContext` has an `IsInMemory()` guard.
- `OnDelete(DeleteBehavior.Restrict)` is needed for `FollowedPeople` to avoid cascade path errors in SQL Server.

---

## ADR-6: Serilog for Structured Logging

**Status:** Accepted

**Context:** We need more useful log output than the default `Console` provider.

**Decision:** Use [Serilog](https://serilog.net/) with a console sink and structured output.

```csharp
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Verbose()
    .Enrich.FromLogContext()
    .WriteTo.Console(outputTemplate: "{Timestamp:HH:mm:ss} [{Level}] {Message}{NewLine}{Exception}")
    .CreateLogger();
```

**Alternatives Considered:**

| Approach | Pros | Cons |
|----------|------|------|
| **Default `ILogger<T>`** | Built-in, no dependencies | Plain text only, no structured output, harder to query |
| **Serilog** | Structured logging, rich ecosystem (sinks for file/DB/Seq/Elastic), `ILogger` integration | Extra dependency, configuration overhead |
| **NLog** | Mature, similar features to Serilog | Less modern API, fewer sink options |

**Why Serilog won:**
- The structured output template shows timestamps and log levels clearly.
- `ILoggerFactory.AddSerilog()` integrates with the built-in `ILogger<T>` — existing `logger.LogInformation()` calls automatically go through Serilog.
- Enrichers like `FromLogContext()` add useful metadata.

**Consequences:**
- The console output is formatted cleanly for development.
- Adding a file or Seq sink requires one line of config.
- The `ErrorHandlingMiddleware` uses `LoggerMessage.Define` for high-performance logging.

---

## ADR-7: Vertical Slice over Layered Architecture

**Status:** Accepted

**Context:** We need an organizational structure that keeps related code together and supports parallel development.

**Decision:** Organize code by **feature** (vertical slices) rather than by **layer** (controllers, services, repositories).

**Alternatives Considered:**

| Approach | Pros | Cons |
|----------|------|------|
| **Layered** (controller → service → repository) | Familiar to most developers | Scattered code, feature changes touch 4+ packages, merge conflicts |
| **Vertical Slices** | High cohesion, parallel work, easy navigation | New developers may find it unfamiliar, shared code must be extracted carefully |
| **Clean Architecture** (onion) | Strong separation of concerns, dependency inversion | Overkill for a CRUD app, too many abstractions |

**Why Vertical Slices won:**
- A feature change (e.g., "add validation to Create Article") touches files in `Features/Articles/Create.cs` — one folder.
- Two developers can work on "Articles" and "Comments" without merge conflicts.
- The controller delegates to MediatR, so there is no "service layer" to split.

**Consequences:**
- `Infrastructure/` holds cross-cutting concerns (DbContext, Security, Errors).
- Feature-specific helpers (like `ArticleExtensions.GetAllData()`) live in the feature folder.
- If two features need the same logic, it is extracted to `Infrastructure/` or a shared service.

---

## ADR-8: JWT Bearer Authentication with Custom Header Format

**Status:** Accepted

**Context:** The RealWorld spec requires `Authorization: Token <jwt>` (not the standard `Bearer <jwt>`).

**Decision:** Use ASP.NET Core's JWT Bearer authentication with an `OnMessageReceived` event that translates the custom scheme.

```csharp
options.Events = new JwtBearerEvents
{
    OnMessageReceived = (context) =>
    {
        var token = context.HttpContext.Request.Headers.Authorization.ToString();
        if (token.StartsWith("Token ", StringComparison.OrdinalIgnoreCase))
        {
            context.Token = token["Token ".Length..].Trim();
        }
        return Task.CompletedTask;
    },
};
```

**Alternatives Considered:**

| Approach | Pros | Cons |
|----------|------|------|
| **Custom middleware** before `UseAuthentication()` | Full control | Reinventing the wheel, not using built-in JWT middleware |
| **`OnMessageReceived` event** (chosen) | Uses standard JWT middleware, one event handler | Slightly non-standard header format |
| **Custom `AuthenticationHandler`** | Maximum flexibility | Significant boilerplate |

**Why `OnMessageReceived` won:**
- The built-in `JwtBearerHandler` handles token validation, expiration, claims transformation.
- The `OnMessageReceived` event is the "extension point" designed exactly for this — customizing how the token is extracted.
- The `[Authorize(AuthenticationSchemes = "Bearer")]` attribute works unchanged.

**Consequences:**
- The header format `Token <jwt>` is translated to the standard `Bearer <jwt>` at the middleware level.
- All other ASP.NET Core security features (policies, claims transformation, `[Authorize]`) work as documented.
- Clients must send `Authorization: Token <jwt>`, not `Authorization: Bearer <jwt>`.

---

## Summary of Dependencies

| Library | Version | Purpose | ADR |
|---------|---------|---------|-----|
| MediatR | 12.5.0 | CQRS message bus | ADR-1 |
| FluentValidation | 12.0.0 | Request validation | ADR-2 |
| AutoMapper | 16.1.1 | Entity → DTO mapping | ADR-3 |
| EF Core (SQLite/SQL Server) | 10.0.2 | ORM / data access | ADR-4, ADR-5 |
| Serilog | 4.3.0 | Structured logging | ADR-6 |
| Swashbuckle (Swagger) | 9.0.6 | API documentation | |
| JWT Bearer | 10.0.2 | Authentication | ADR-8 |

---

**← [Previous: Java ↔ .NET Cheatsheet](./java-dotnet-cheatsheet.md)** • **[Back to Documentation Home →](../README.md)**
