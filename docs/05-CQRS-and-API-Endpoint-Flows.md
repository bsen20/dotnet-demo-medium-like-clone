# CQRS and API Endpoint Flows

## CQRS: Command-Query Responsibility Segregation

CQRS separates **writes** (Commands) from **reads** (Queries). In this project, every action is either:
- A **Command** — changes state (Create, Edit, Delete, Favorite, Follow).
- A **Query** — returns data (Get Article, List Articles, Get Tags).

Each implements `IRequest<TResponse>` (for Commands) or `IRequest<TResponse>` (for Queries) from the **MediatR** library.

---

## MediatR: The In-Process Message Bus

MediatR is a simple publish/subscribe system. Instead of a Controller calling a Service directly:

```csharp
// WITHOUT MediatR (tight coupling)
public class ArticlesController
{
    private readonly IArticleService _articleService;
    public async Task<ArticleEnvelope> Create(ArticleData data)
        => await _articleService.CreateAsync(data);
}
```

With MediatR, the controller sends a **message** and does not know or care who handles it:

```csharp
// WITH MediatR (decoupled)
public class ArticlesController(IMediator mediator) : Controller
{
    [HttpPost]
    public Task<ArticleEnvelope> Create([FromBody] Create.Command command, CancellationToken ct)
        => mediator.Send(command, ct);   // ← sends message to whoever handles it
}
```

### Why MediatR?

- **Thin Controllers:** Controllers are 5-10 lines. No business logic.
- **Single Responsibility:** Each handler does exactly one thing.
- **Pipeline Behaviors:** Validation, transactions, logging — all applied automatically to every handler via decorators.
- **Testability:** You test handlers in isolation without HTTP or controllers.

---

## The MediatR Pipeline with Behaviors

When you call `mediator.Send(command)`, the request flows through a pipeline:

```mermaid
flowchart TD
    subgraph "MediatR Pipeline"
        direction TB
        SEND["mediator.Send(command)"] --> V

        subgraph V["ValidationPipelineBehavior (Transient)"]
            V1["Runs all registered
            IValidator&lt;TRequest&gt;"]
            V1 --> |"Valid"| PASS1["await next()"]
            V1 --> |"Invalid"| FAIL1["throws
            ValidationException"]
        end

        PASS1 --> T

        subgraph T["DBContextTransactionPipelineBehavior (Scoped)"]
            T1["context.BeginTransaction()"]
            T1 --> T2["await next()"]
            T2 --> |"Success"| T3["context.CommitTransaction()"]
            T2 --> |"Exception"| T4["context.RollbackTransaction()
            re-throw"]
        end

        T3 --> H

        subgraph H["Actual Handler"]
            H1["Business logic runs"]
            H1 --> H2["Returns TResponse"]
        end

        FAIL1 --> E1["ErrorHandlingMiddleware
        returns 400"]
        T4 --> E2["ErrorHandlingMiddleware
        returns error status"]
    end

    H2 --> R1["Response returned to controller"]
    E1 --> R2["Error JSON response"]
    E2 --> R2

    style V fill:#e7f5ff,stroke:#4a9eff
    style T fill:#fff3e0,stroke:#ff9800
    style H fill:#e8f5e9,stroke:#4caf50
    style FAIL1 fill:#ffebee,stroke:#f44336
    style T4 fill:#ffebee,stroke:#f44336
```

Behaviors are registered in `ServicesExtensions.cs`:

```csharp
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(ValidationPipelineBehavior<,>));
services.AddScoped(typeof(IPipelineBehavior<,>), typeof(DBContextTransactionPipelineBehavior<,>));
```

They wrap every request — you never call them manually.

---

## Deep Dive 1: Write Operation — Create Article

### Complete Sequence Diagram

```mermaid
sequenceDiagram
    participant Client as HTTP Client
    participant MW as Middleware Pipeline
    participant Ctl as ArticlesController
    participant M as MediatR
    participant Val as ValidationBehavior
    participant Tx as TransactionBehavior
    participant H as Create.Handler
    participant DB as SQLite Database

    Client->>+MW: POST /articles {title, desc, body, tagList}
    Note over MW: Authorization: Token &lt;jwt&gt;

    MW->>MW: ErrorHandlingMiddleware (try/catch wrap)
    MW->>MW: UseCors()
    MW->>MW: UseAuthentication() ← validates JWT
    MW->>+Ctl: Route to [Authorize] controller action

    Ctl->>+M: mediator.Send(Create.Command)

    Note over M: --- Pipeline Behavior 1 ---
    M->>+Val: IPipelineBehavior
    Val->>Val: Run CommandValidator
    Note over Val: RuleFor Title.NotEmpty, etc.
    Val-->>-M: Valid (pass to next)

    Note over M: --- Pipeline Behavior 2 ---
    M->>+Tx: IPipelineBehavior
    Tx->>Tx: context.BeginTransaction()
    Tx->>+H: await next()

    Note over H: --- Business Logic ---
    H->>DB: Find author by username (from JWT)
    DB-->>H: Person (author)

    H->>DB: FindOrCreate each tag
    DB-->>H: Tag list

    H->>H: Create Article entity
    H->>DB: Add Article
    H->>DB: Add ArticleTags (join records)
    H->>DB: SaveChangesAsync()
    DB-->>H: Article persisted

    H-->>-Tx: Return ArticleEnvelope

    Tx->>Tx: context.CommitTransaction()
    Tx-->>-M: Return result

    M-->>-Ctl: ArticleEnvelope

    Ctl-->>-MW: 200 OK + JSON
    MW-->>-Client: { "article": { "slug": "...", ... } }
```

### Step 1: Request Enters Middleware Pipeline

### Step 1: Request Enters Middleware Pipeline

```
UseMiddleware<ErrorHandlingMiddleware>()    ← wraps in try/catch
UseCors()                                    ← adds CORS headers
UseAuthentication()                          ← validates JWT, sets User.Identity
UseMvc()                                     ← routes to controller
```

### Step 2: Controller Receives the Request

```csharp
// src/Conduit/Features/Articles/ArticlesController.cs
[HttpPost]
[Authorize(AuthenticationSchemes = JwtIssuerOptions.Schemes)]
public Task<ArticleEnvelope> Create(
    [FromBody] Create.Command command,
    CancellationToken cancellationToken
) => mediator.Send(command, cancellationToken);
```

The `[Authorize]` attribute ensures only authenticated users can create articles. ASP.NET Core checks the JWT before the method executes.

### Step 3: MediatR Pipeline — ValidationBehavior

```csharp
// src/Conduit/Infrastructure/ValidationPipelineBehavior.cs
public class ValidationPipelineBehavior<TRequest, TResponse>(
    IEnumerable<IValidator<TRequest>> validators
) : IPipelineBehavior<TRequest, TResponse>
{
    public async Task<TResponse> Handle(TRequest request, ...)
    {
        var failures = validators
            .Select(v => v.Validate(context))
            .SelectMany(result => result.Errors)
            .ToList();

        if (failures.Count != 0)
            throw new ValidationException(failures);

        return await next();
    }
}
```

The validator (from `Create.cs`) runs:

```csharp
// src/Conduit/Features/Articles/Create.cs
public class ArticleDataValidator : AbstractValidator<ArticleData>
{
    public ArticleDataValidator()
    {
        RuleFor(x => x.Title).NotNull().NotEmpty();
        RuleFor(x => x.Description).NotNull().NotEmpty();
        RuleFor(x => x.Body).NotNull().NotEmpty();
    }
}
```

If `title` is null, a `ValidationException` is thrown. The `ErrorHandlingMiddleware` catches it and returns 400.

### Step 4: MediatR Pipeline — TransactionBehavior

```csharp
// src/Conduit/Infrastructure/DBContextTransactionPipelineBehavior.cs
public class DBContextTransactionPipelineBehavior<TRequest, TResponse>(ConduitContext context)
    : IPipelineBehavior<TRequest, TResponse>
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, ...)
    {
        context.BeginTransaction();
        try
        {
            var result = await next();
            context.CommitTransaction();
            return result;
        }
        catch
        {
            context.RollbackTransaction();
            throw;
        }
    }
}
```

This is the .NET equivalent of `@Transactional` in Spring — automatic rollback on any exception.

### Step 5: The Handler Executes Business Logic

```csharp
// src/Conduit/Features/Articles/Create.cs
public class Handler(ConduitContext context, ICurrentUserAccessor currentUserAccessor)
    : IRequestHandler<Command, ArticleEnvelope>
{
    public async Task<ArticleEnvelope> Handle(Command message, CancellationToken cancellationToken)
    {
        // 5a. Resolve the author from the JWT token
        var author = await context.Persons.FirstAsync(
            x => x.Username == currentUserAccessor.GetCurrentUsername(),
            cancellationToken
        );

        // 5b. Find or create tags
        var tags = new List<Tag>();
        foreach (var tag in (message.Article.TagList ?? Enumerable.Empty<string>()))
        {
            var t = await context.Tags.FindAsync(tag);
            if (t == null)
            {
                t = new Tag { TagId = tag };
                await context.Tags.AddAsync(t, cancellationToken);
                await context.SaveChangesAsync(cancellationToken);  // Save immediately for reuse
            }
            tags.Add(t);
        }

        // 5c. Create the Article entity
        var article = new Article
        {
            Author = author,
            Body = message.Article.Body,
            CreatedAt = DateTime.UtcNow,
            UpdatedAt = DateTime.UtcNow,
            Description = message.Article.Description,
            Title = message.Article.Title,
            Slug = message.Article.Title.GenerateSlug(),  // ← Extension method
        };
        await context.Articles.AddAsync(article, cancellationToken);

        // 5d. Create join records (Article <-> Tag)
        await context.ArticleTags.AddRangeAsync(
            tags.Select(x => new ArticleTag { Article = article, Tag = x }),
            cancellationToken
        );

        // 5e. Persist everything
        await context.SaveChangesAsync(cancellationToken);

        return new ArticleEnvelope(article);
    }
}
```

### Step 6: Response Flows Back

The `ArticleEnvelope` is serialized to JSON and returned:

```json
{
  "article": {
    "slug": "how-to-...",
    "title": "How to...",
    "description": "...",
    "body": "...",
    "tagList": ["dotnet"],
    "createdAt": "2024-...",
    "updatedAt": "2024-..."
  }
}
```

---

## Deep Dive 2: Read Operation — Get Article

### Complete Sequence Diagram

```mermaid
sequenceDiagram
    participant Client as HTTP Client
    participant MW as Middleware Pipeline
    participant Ctl as ArticlesController
    participant M as MediatR
    participant Val as ValidationBehavior
    participant H as Details.QueryHandler
    participant DB as SQLite Database

    Client->>+MW: GET /articles/how-to-dotnet

    MW->>MW: ErrorHandlingMiddleware
    MW->>MW: UseCors()
    MW->>MW: UseAuthentication() ← (no [Authorize], but token checked if present)
    MW->>+Ctl: Route to controller action

    Ctl->>+M: mediator.Send(Details.Query("how-to-dotnet"))

    Note over M: --- ValidationBehavior ---
    M->>+Val: IPipelineBehavior
    Val->>Val: Run QueryValidator
    Note over Val: RuleFor Slug.NotEmpty
    Val-->>-M: Valid (pass to next)

    Note over M: --- No TransactionBehavior for reads ---
    Note over M: Transaction behavior handles both, but
    Note over M: read-only queries don't change state

    M->>+H: Execute handler

    Note over H: --- LINQ Query ---
    H->>DB: context.Articles.GetAllData()
    Note over H: .Include(Author)
    Note over H: .Include(ArticleFavorites)
    Note over H: .Include(ArticleTags)
    Note over H: .AsNoTracking()

    H->>DB: .FirstOrDefaultAsync(a => a.Slug == slug)
    DB-->>H: Article with all related data or null

    alt Article not found
        H->>H: throw RestException(404)
        H-->>MW: ErrorHandlingMiddleware catches
        MW-->>Client: 404 { "errors": { "Article": "not found" } }
    else Article found
        H-->>M: Return ArticleEnvelope
        M-->>Ctl: ArticleEnvelope
        Ctl-->>MW: 200 OK
        MW-->>-Client: { "article": { "slug": "...", ... } }
    end
```

### Step 1: Middleware Pipeline

Same as before, but note: **no `[Authorize]` attribute** on the GET endpoint — anyone can read articles.

### Step 2: Controller

```csharp
// src/Conduit/Features/Articles/ArticlesController.cs
[HttpGet("{slug}")]
public Task<ArticleEnvelope> Get(string slug, CancellationToken cancellationToken) =>
    mediator.Send(new Details.Query(slug), cancellationToken);
```

The route value `{slug}` is bound to the `slug` parameter automatically.

### Step 3: MediatR Pipeline (Validation Only)

```csharp
// src/Conduit/Features/Articles/Details.cs
public record Query(string Slug) : IRequest<ArticleEnvelope>;

public class QueryValidator : AbstractValidator<Query>
{
    public QueryValidator() => RuleFor(x => x.Slug).NotNull().NotEmpty();
}
```

Validates that `slug` is not null/empty.

### Step 4: Handler Executes the LINQ Query

```csharp
// src/Conduit/Features/Articles/Details.cs
public class QueryHandler(ConduitContext context) : IRequestHandler<Query, ArticleEnvelope>
{
    public async Task<ArticleEnvelope> Handle(Query message, CancellationToken cancellationToken)
    {
        var article = await context
            .Articles
            .GetAllData()    // ← Includes Author, Favorites, Tags
            .FirstOrDefaultAsync(x => x.Slug == message.Slug, cancellationToken);

        if (article == null)
        {
            throw new RestException(HttpStatusCode.NotFound, new { Article = Constants.NOT_FOUND });
        }
        return new ArticleEnvelope(article);
    }
}
```

**What happens here:**

1. `context.Articles` creates a `DbSet<Article>` queryable.
2. `.GetAllData()` adds `.Include(x => x.Author)`, `.Include(x => x.ArticleFavorites)`, `.Include(x => x.ArticleTags)`.
3. `.AsNoTracking()` tells EF Core not to track changes (performance optimization).
4. `.FirstOrDefaultAsync(x => x.Slug == slug)` generates SQL:

```sql
SELECT a.*, p.*, af.*, at.*
FROM Articles a
LEFT JOIN Persons p ON a.AuthorId = p.PersonId
LEFT JOIN ArticleFavorites af ON a.ArticleId = af.ArticleId
LEFT JOIN ArticleTags at ON a.ArticleId = at.ArticleId
WHERE a.Slug = @p0
LIMIT 1
```

5. If no article is found, `RestException` is thrown with 404 status.
6. If found, the `Article` object (with its populated navigation properties) is wrapped in `ArticleEnvelope` and serialized to JSON.

---

## Summary: Controller → MediatR Pattern

Every endpoint in this project follows the exact same pattern:

```csharp
[HttpGet("{slug}")]
public Task<ArticleEnvelope> Get(string slug, CancellationToken cancellationToken) =>
    mediator.Send(new Details.Query(slug), cancellationToken);

[HttpPost]
public Task<ArticleEnvelope> Create([FromBody] Create.Command command, CancellationToken ct) =>
    mediator.Send(command, ct);

[HttpPut("{slug}")]
public Task<ArticleEnvelope> Edit(string slug, [FromBody] Edit.Model model, CancellationToken ct) =>
    mediator.Send(new Edit.Command(model, slug), ct);

[HttpDelete("{slug}")]
public Task Delete(string slug, CancellationToken cancellationToken) =>
    mediator.Send(new Delete.Command(slug), cancellationToken);
```

The controller never does more than:
1. Accept parameters from the route/body.
2. Create a Command/Query object.
3. Call `mediator.Send()`.
4. Return the result.

---

## Spring/Hibernate Analogy

| Spring Concept              | .NET Equivalent in This Project      |
| --------------------------- | ------------------------------------ |
| `@PostMapping` + `@Valid`   | `[HttpPost]` + FluentValidation      |
| `@Transactional`            | `DBContextTransactionPipelineBehavior` |
| `ModelMapper`               | AutoMapper                           |
| `AuthenticationPrincipal`   | `ICurrentUserAccessor`               |
| `ResponseEntity`            | Controller returns `Task<T>` directly |
| Service layer               | MediatR Handler                      |

---

**← [Previous: EF Core and LINQ](./04-EF-Core-and-LINQ.md)** • **[Next: Validation and Mapping →](./06-Validation-and-Mapping.md)**
