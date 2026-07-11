# Dependency Injection

## The Built-in .NET DI Container

Unlike Spring which requires a separate IoC container (or Boot's auto-configuration), **ASP.NET Core has DI built-in from the start**. You register everything in `IServiceCollection`, typically via extension methods.

### Lifetimes (Analogous to Spring Scopes)

```mermaid
flowchart LR
    subgraph Transient["AddTransient - New every time"]
        direction TB
        T1["① Request A"] --> TI1["new Instance #1"]
        T2["② Request A (again)"] --> TI2["new Instance #2"]
        T3["③ Request B"] --> TI3["new Instance #3"]
    end

    subgraph Scoped["AddScoped - One per HTTP request"]
        direction TB
        S1["Request A"] --> SI1["Instance A"]
        S2["Within Request A"] --> SI1
        S3["Request B"] --> SI2["Instance B"]
    end

    subgraph Singleton["AddSingleton - One for app lifetime"]
        direction TB
        G1["① Any request"] --> GI["Single Instance"]
        G2["② Any other request"] --> GI
        G3["③ Whole app lifetime"] --> GI
    end

    Transient --> Scoped --> Singleton
```

| .NET Lifetime     | Spring Analogy       | When to Use                                                   |
| ----------------- | -------------------- | ------------------------------------------------------------- |
| `AddTransient`    | `@Bean` (prototype)  | Stateless, lightweight services (validators, pipeline behaviors) |
| `AddScoped`       | `@RequestScope`      | Stateful per-request services (DbContext, current user accessor) |
| `AddSingleton`    | `@Bean` (singleton)  | Infrastructure shared across all requests (`IHttpContextAccessor`) |

---

## Where Registration Happens

All DI registration is in `src/Conduit/ServicesExtensions.cs`:

```csharp
// src/Conduit/ServicesExtensions.cs

public static void AddConduit(this IServiceCollection services)
{
    // --- MEDIATR (registers all IRequestHandlers automatically) ---
    services.AddMediatR(cfg =>
        cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly())
    );

    // --- PIPELINE BEHAVIORS (decorate every MediatR request) ---
    services.AddTransient(
        typeof(IPipelineBehavior<,>),
        typeof(ValidationPipelineBehavior<,>)
    );
    services.AddScoped(
        typeof(IPipelineBehavior<,>),
        typeof(DBContextTransactionPipelineBehavior<,>)
    );

    // --- FLUENT VALIDATION (auto-discover validators) ---
    services.AddValidatorsFromAssemblyContaining<Details.QueryValidator>();

    // --- AUTOMAPPER (scan for Profile classes) ---
    services.AddAutoMapper(cfg => cfg.AddMaps(typeof(Program)));

    // --- APPLICATION SERVICES (scoped per request) ---
    services.AddScoped<IPasswordHasher, PasswordHasher>();
    services.AddScoped<IJwtTokenGenerator, JwtTokenGenerator>();
    services.AddScoped<ICurrentUserAccessor, CurrentUserAccessor>();
    services.AddScoped<IProfileReader, ProfileReader>();

    // --- INFRASTRUCTURE (singleton — lives forever) ---
    services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
}
```

`AddConduit()` is called from `Program.cs`:

```csharp
// src/Conduit/Program.cs
builder.Services.AddConduit();
```

---

## Primary Constructor Injection (.NET 8+ C# 12 Feature)

This codebase uses **primary constructors** heavily. Instead of writing:

```csharp
// Traditional way (still valid, more verbose)
public class Handler : IRequestHandler<Command, ArticleEnvelope>
{
    private readonly ConduitContext _context;
    private readonly ICurrentUserAccessor _currentUserAccessor;

    public Handler(ConduitContext context, ICurrentUserAccessor currentUserAccessor)
    {
        _context = context;
        _currentUserAccessor = currentUserAccessor;
    }
    ...
}
```

The project uses the concise primary constructor syntax:

```csharp
// src/Conduit/Features/Articles/Create.cs
public class Handler(ConduitContext context, ICurrentUserAccessor currentUserAccessor)
    : IRequestHandler<Command, ArticleEnvelope>
{
    public async Task<ArticleEnvelope> Handle(Command message, CancellationToken cancellationToken)
    {
        var author = await context.Persons.FirstAsync(
            x => x.Username == currentUserAccessor.GetCurrentUsername(),
            cancellationToken
        );
        // ...
    }
}
```

The compiler generates `private readonly` fields for `context` and `currentUserAccessor` automatically. You use them directly by name.

---

## How DbContext Is Registered

The `ConduitContext` (DbContext) is registered in `Program.cs` via `AddDbContext`:

```csharp
// src/Conduit/Program.cs
builder.Services.AddDbContext<ConduitContext>(options =>
{
    if (databaseProvider == "sqlite")
        options.UseSqlite(connectionString);
    else if (databaseProvider == "sqlserver")
        options.UseSqlServer(connectionString);
});
```

`AddDbContext` automatically registers the context as **scoped** (one instance per HTTP request by default), which pairs perfectly with MediatR's scoped transaction behavior.

---

## How It All Connects

```mermaid
sequenceDiagram
    participant Client as HTTP Client
    participant DI as DI Container
    participant Ctrl as Controller
    participant MediatR as MediatR
    participant ValBeh as ValidationBehavior (Transient)
    participant TxBeh as TransactionBehavior (Scoped)
    participant Handler as Handler
    participant Ctx as Same DbContext (Scoped)
    participant DB as SQLite Database

    Note over DI: ServicesExtensions.AddConduit() configures container

    Client->>+Ctrl: HTTP Request
    Note over Ctrl: Controller receives IMediator via constructor injection

    Ctrl->>+MediatR: mediator.Send(command)
    MediatR->>+ValBeh: First behavior in pipeline
    Note over ValBeh: Transient: new instance each time

    ValBeh->>+TxBeh: await next()
    Note over TxBeh: Scoped: same instance as handler

    TxBeh->>+Handler: await next()
    Handler->>Ctx: Query/Save via ConduitContext
    Note over Ctx: Scoped: same instance as TxBeh

    Ctx->>DB: Execute SQL
    DB-->>Ctx: Results

    Ctx-->>Handler: return data
    Handler-->>TxBeh: return result
    TxBeh-->>ValBeh: commit transaction
    ValBeh-->>MediatR: return response
    MediatR-->>Ctrl: return envelope
    Ctrl-->>-Client: HTTP Response

    Note over DI: Scoped instances disposed after response
```

---

## Spring/Hibernate Analogy

| Spring Concept             | .NET Equivalent in This Project          |
| -------------------------- | ---------------------------------------- |
| `@Autowired`               | Constructor injection (primary constructor) |
| `@ComponentScan`           | `AddMediatR()` + `AddValidatorsFromAssemblyContaining<>()` |
| `@Scope("prototype")`      | `AddTransient`                            |
| `@Scope("request")`        | `AddScoped`                               |
| `@Scope("singleton")`      | `AddSingleton`                            |
| `@Configuration` class     | `ServicesExtensions.cs` extension methods |
| `@Bean` factory method     | `services.AddScoped<Interface, Impl>()`    |

---

**← [Previous: Pipeline and Middleware](./02-Pipeline-and-Middleware.md)** • **[Next: EF Core and LINQ →](./04-EF-Core-and-LINQ.md)**
