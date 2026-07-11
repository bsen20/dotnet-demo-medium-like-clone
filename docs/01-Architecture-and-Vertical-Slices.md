# Architecture: Vertical Slices vs. Layered Architecture

## The Folder Structure

Open `src/Conduit/` and you will see this layout:

```
src/Conduit/
├── Program.cs                 # Entry point (like a Spring Boot Application class)
├── ServicesExtensions.cs      # DI registration extension methods
├── Domain/                    # Entity classes (like JPA @Entity POJOs)
├── Infrastructure/            # Cross-cutting concerns: DbContext, security, errors
└── Features/                  # <--- THE CORE — organized by business feature
    ├── Articles/
    │   ├── ArticlesController.cs
    │   ├── Create.cs          # Command, Validator, Handler — all in one file
    │   ├── Details.cs         # Query, Validator, Handler
    │   ├── Edit.cs
    │   ├── Delete.cs
    │   └── List.cs
    ├── Users/
    ├── Comments/
    ├── Profiles/
    ├── Favorites/
    ├── Followers/
    └── Tags/
```

This is a **Vertical Slice Architecture**, not the traditional **Layered Architecture** you might know from Spring.

---

## Layered Architecture (What You Know from Spring)

In a typical Spring Boot + Hibernate app, you organize by **technical role**:

```
com/myapp/
├── controller/        # All @RestController classes
├── service/           # All @Service classes
├── repository/        # All JPA Repository interfaces
└── model/             # All @Entity classes
```

**Problem:** When you need to add one feature ("Create Article"), you touch **four packages** across **four files**. Related code is scattered. Cohesion is low.

```mermaid
flowchart TD
    subgraph "Layered Architecture (Spring)"
        direction TB
        C[controller/] --> S[service/]
        S --> R[repository/]
        R --> M[model/]

        C2["ArticleController.java"] -.-> C
        S2["ArticleService.java"] -.-> S
        R2["ArticleRepository.java"] -.-> R
        M2["ArticleEntity.java"] -.-> M
    end

    subgraph "Vertical Slice Architecture (.NET)"
        direction TB
        F1["Features/Articles/
┌──────────────────┐
│ ArticlesController │
│ Create.cs          │
│ Details.cs         │
│ Edit.cs            │
│ Delete.cs          │
│ List.cs           │
│ ArticleEnvelope.cs │
└──────────────────┘"]

        F2["Features/Comments/
┌──────────────────┐
│ CommentsController│
│ Create.cs         │
│ Delete.cs         │
│ List.cs          │
└──────────────────┘"]

        F3["Features/Users/
┌──────────────────┐
│ UsersController   │
│ UserController    │
│ Create.cs         │
│ Login.cs          │
│ Edit.cs           │
│ Details.cs        │
└──────────────────┘"]
    end

    subgraph "Feature File Structure (Create.cs)"
        direction TB
        CMD["Command record
        (data contract)"]
        VAL["Validator class
        (validation rules)"]
        HDL["Handler class
        (business logic)"]
        CMD --> VAL --> HDL
    end
```

---

## Vertical Slice Architecture (How This Project Works)

In vertical slices, you organize by **business feature**. Each feature folder holds **everything it needs**:

```
Features/Articles/
├── ArticlesController.cs   # HTTP endpoint (like @RestController)
├── Create.cs               # Command + Validator + Handler (like @Service + @Repository in one)
├── Details.cs              # Query + Validator + Handler
├── Edit.cs
├── Delete.cs
├── List.cs
├── ArticleEnvelope.cs      # Response DTO
└── ArticlesEnvelope.cs     # Response DTO (list wrapper)
```

**How it works:** When the `POST /articles` request arrives, every piece of logic needed to fulfill that request is within the `Features/Articles/` folder. The controller just delegates to MediatR, and the Handler in `Create.cs` does all the work.

### Why This Approach?

- **Cohesion:** All code for "Create Article" lives in `Create.cs`. You never jump between 4 packages.
- **Discoverability:** If you want to change how article creation works, you open one folder, one file.
- **Parallel work:** Two developers can work on "Articles" and "Comments" without merge conflicts — they touch different folders.
- **Simpler mental model:** Each feature is a self-contained "slice" from the HTTP endpoint to the database.

### The "One Class Per File" Convention

Within each feature file (e.g., `Create.cs`), you will typically find **three classes in one file**:

```csharp
// src/Conduit/Features/Articles/Create.cs
namespace Conduit.Features.Articles;

// 1. The Command (what data is needed)
public record Command(ArticleData Article) : IRequest<ArticleEnvelope>;

// 2. The Validator (FluentValidation rules)
public class CommandValidator : AbstractValidator<Command> { ... }

// 3. The Handler (the actual business logic)
public class Handler(ConduitContext context, ICurrentUserAccessor currentUserAccessor)
    : IRequestHandler<Command, ArticleEnvelope> { ... }
```

This is idiomatic C# — using `record` types for immutability, primary constructors for DI, and keeping related types close together.

---

## Spring/Hibernate Analogy

| Spring Concept                       | .NET Equivalent in This Project          |
| ------------------------------------ | ---------------------------------------- |
| `@RestController`                    | `Controller` subclass with `[Route]`     |
| `@Service`                           | MediatR `IRequestHandler<>` (in feature file) |
| `@Repository` / `EntityManager`      | `ConduitContext` (the DbContext)          |
| `@Entity`                            | POCO class in `Domain/` folder            |
| `@Transactional`                     | `DBContextTransactionPipelineBehavior`    |
| `@Valid` + `BindingResult`           | FluentValidation + `ValidationPipelineBehavior` |
| `SecurityContextHolder`              | `ICurrentUserAccessor`                    |
| `application.properties`             | `Program.cs` + environment variables      |

---

## Request Flow Through a Vertical Slice

```mermaid
sequenceDiagram
    participant Client as HTTP Client
    participant Pipe as Middleware Pipeline
    participant Ctrl as ArticlesController
    participant MediatR as MediatR
    participant PipeBeh as Pipeline Behaviors
    participant Handler as Create.Handler
    participant DB as SQLite Database

    Client->>Pipe: POST /articles {title, description, body, tagList}
    Note over Pipe: ErrorHandlingMiddleware → CORS → Auth → MVC
    Pipe->>Ctrl: Route to controller action
    Ctrl->>MediatR: mediator.Send(new Create.Command(article))
    MediatR->>PipeBeh: Run ValidationPipelineBehavior
    PipeBeh-->>MediatR: Valid (no errors)
    MediatR->>PipeBeh: Run DBContextTransactionPipelineBehavior
    PipeBeh->>Handler: Execute business logic
    Handler->>DB: Find author by username
    Handler->>DB: Find or create tags
    Handler->>DB: Add Article + ArticleTags
    Handler->>DB: SaveChangesAsync()
    DB-->>Handler: Article persisted
    Handler-->>PipeBeh: Return ArticleEnvelope
    PipeBeh-->>MediatR: Transaction committed
    MediatR-->>Ctrl: Return ArticleEnvelope
    Ctrl-->>Pipe: 200 OK + JSON
    Pipe-->>Client: HTTP Response
```

---

## The Domain Folder (Entities)

The `Domain/` folder (`src/Conduit/Domain/`) contains plain C# classes that map to database tables — analogous to JPA `@Entity` classes:

```csharp
// src/Conduit/Domain/Article.cs
public class Article
{
    public int ArticleId { get; init; }
    public string? Slug { get; set; }
    public string? Title { get; set; }
    public string? Description { get; set; }
    public string? Body { get; set; }
    public Person? Author { get; init; }
    public List<Comment> Comments { get; init; } = new();
    public List<ArticleTag> ArticleTags { get; init; } = new();
    public List<ArticleFavorite> ArticleFavorites { get; init; } = new();
    public DateTime CreatedAt { get; init; }
    public DateTime UpdatedAt { get; set; }

    [NotMapped]
    public bool Favorited => ArticleFavorites.Count != 0;

    [NotMapped]
    public int FavoritesCount => ArticleFavorites?.Count ?? 0;

    [NotMapped]
    public List<string> TagList =>
        [.. ArticleTags.Where(x => x.TagId is not null).Select(x => x.TagId!)];
}
```

Key differences from JPA:
- **No XML or annotation-based mapping** — EF Core uses **convention over configuration**. A property named `ArticleId` is automatically the primary key.

```mermaid
erDiagram
    Article {
        int ArticleId PK
        string Slug
        string Title
        string Description
        string Body
        datetime CreatedAt
        datetime UpdatedAt
    }
    Person {
        int PersonId PK
        string Username
        string Email
        string Bio
        string Image
        bytes Hash
        bytes Salt
    }
    Tag {
        string TagId PK
    }
    Comment {
        int CommentId PK
        string Body
        int AuthorId FK
        int ArticleId FK
        datetime CreatedAt
        datetime UpdatedAt
    }
    ArticleTag {
        int ArticleId FK
        string TagId FK
    }
    ArticleFavorite {
        int ArticleId FK
        int PersonId FK
    }
    FollowedPeople {
        int ObserverId FK
        int TargetId FK
    }

    Article ||--o{ Comment : "has"
    Article ||--o{ ArticleTag : "tagged with"
    Article ||--o{ ArticleFavorite : "favorited by"
    Person ||--o{ Comment : "writes"
    Person ||--o{ ArticleFavorite : "favorites"
    Person ||--o{ FollowedPeople : "follows (observer)"
    Person ||--o{ FollowedPeople : "followed by (target)"
    Tag ||--o{ ArticleTag : "used in"
    ArticleTag }o--|| Article : ""
    ArticleTag }o--|| Tag : ""
    ArticleFavorite }o--|| Article : ""
    ArticleFavorite }o--|| Person : ""
    FollowedPeople }o--|| Person : "observer"
    FollowedPeople }o--|| Person : "target"
```
- **Navigation properties** are just `List<T>`, not lazy-load proxies (in this project, `.Include()` is used eagerly).
- **`[NotMapped]`** works like JPA's `@Transient` — the property is computed at runtime, not stored.
- **`[JsonIgnore]`** prevents serialization cycles (e.g., `Article.ArticleTags` is used internally but not exposed in the API).

---

## The Infrastructure Folder

The `Infrastructure/` folder (`src/Conduit/Infrastructure/`) holds cross-cutting concerns that span multiple features:

| File                          | Purpose                                                      |
| ----------------------------- | ------------------------------------------------------------ |
| `ConduitContext.cs`           | The EF Core DbContext (like `SessionFactory` + `EntityManager`) |
| `CurrentUserAccessor.cs`      | Extracts the current username from the JWT token             |
| `Slug.cs`                     | URL slug generation extension method                         |
| `ValidationPipelineBehavior.cs` | MediatR pipeline behavior that runs FluentValidation       |
| `DBContextTransactionPipelineBehavior.cs` | Wraps each request in a database transaction          |
| `ValidatorActionFilter.cs`    | ASP.NET filter for model state validation before the controller |
| `Errors/ErrorHandlingMiddleware.cs` | Global exception handler (like `@ControllerAdvice`)    |
| `Errors/RestException.cs`     | Custom exception with HTTP status code                       |
| `Security/JwtTokenGenerator.cs` | Creates JWT tokens                                          |
| `Security/PasswordHasher.cs`  | Hashes passwords with HMACSHA512                             |

---

**← [Back to README](./README.md)** • **[Next: Pipeline and Middleware →](./02-Pipeline-and-Middleware.md)**
