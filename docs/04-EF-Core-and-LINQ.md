# Entity Framework Core and LINQ

## EF Core vs. Hibernate

Entity Framework Core (EF Core) is Microsoft's ORM — analogous to Hibernate/JPA in the Java world. Here is the mapping:

| Hibernate Concept             | EF Core Concept                      |
| ----------------------------- | ------------------------------------ |
| `SessionFactory`              | `DbContext` (configured in DI)       |
| `EntityManager` / `Session`   | `DbContext` instance (scoped)        |
| `@Entity`                     | POCO class (no base class required)  |
| `@Id` / `@GeneratedValue`     | Convention: `{ClassName}Id` property |
| `@Table`                      | By convention, the class name plural |
| `@Column`                     | By convention, the property name     |
| `@OneToMany` / `@ManyToOne`   | Navigation properties (`List<T>`)    |
| `@ManyToMany`                 | Explicit join entity                 |
| HQL / JPQL                    | LINQ (language-integrated queries)   |
| Criteria API                  | LINQ method syntax                   |
| Lazy loading (default)        | **Eager loading** via `.Include()` (in this project) |
| `session.save()`              | `dbContext.Add()`                    |
| `session.createQuery()`       | `dbContext.Set<T>().Where(...)`      |

---

## Entity Relationship Diagram

```mermaid
erDiagram
    Article ||--o{ Comment : "has"
    Article ||--o{ ArticleTag : "tagged with"
    Article ||--o{ ArticleFavorite : "favorited by"
    Person ||--o{ Comment : "writes"
    Person ||--o{ ArticleFavorite : "favorites"
    Person ||--o{ FollowedPeople : "follows (observer)"
    Person ||--o{ FollowedPeople : "followed by (target)"
    Tag ||--o{ ArticleTag : "used in"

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

    ArticleTag }o--|| Article : ""
    ArticleTag }o--|| Tag : ""
    ArticleFavorite }o--|| Article : ""
    ArticleFavorite }o--|| Person : ""
    FollowedPeople }o--|| Person : "observer"
    FollowedPeople }o--|| Person : "target"
```

## The DbContext: ConduitContext

```csharp
// src/Conduit/Infrastructure/ConduitContext.cs

public class ConduitContext(DbContextOptions options) : DbContext(options)
{
    public DbSet<Article> Articles { get; init; } = null!;
    public DbSet<Comment> Comments { get; init; } = null!;
    public DbSet<Person> Persons { get; init; } = null!;
    public DbSet<Tag> Tags { get; init; } = null!;
    public DbSet<ArticleTag> ArticleTags { get; init; } = null!;
    public DbSet<ArticleFavorite> ArticleFavorites { get; init; } = null!;
    public DbSet<FollowedPeople> FollowedPeople { get; init; } = null!;
}
```

- Each `DbSet<T>` property corresponds to a database table.
- The `= null!` tells the compiler "this will be initialized by EF Core at runtime, trust me" — it's a null-suppression operator, not an actual null assignment.
- Configuration happens in `OnModelCreating` (called once at startup) where composite keys and relationships are defined.

---

## Entity Mapping: Convention + Fluent API

### Convention-Based Mapping (No Annotations Needed)

```csharp
// src/Conduit/Domain/Article.cs
public class Article
{
    public int ArticleId { get; init; }   // ← Convention: "ArticleId" → primary key
    public string? Slug { get; set; }
    public string? Title { get; set; }
    public Person? Author { get; init; }  // ← Navigation property
    public List<ArticleTag> ArticleTags { get; init; } = new(); // ← Collection nav
}
```

EF Core conventions automatically:
- Treat `ArticleId` as the primary key (auto-increment integer).
- Create a foreign key `Author` → `Person` by convention.
- Create a join table via the explicit `ArticleTag` entity.

### Fluent API Configuration (in OnModelCreating)

Composite keys and cascade-delete behavior are configured explicitly:

```csharp
// src/Conduit/Infrastructure/ConduitContext.cs : OnModelCreating

modelBuilder.Entity<ArticleTag>(b =>
{
    b.HasKey(t => new { t.ArticleId, t.TagId });  // Composite primary key
    b.HasOne(pt => pt.Article).WithMany(p => p.ArticleTags).HasForeignKey(pt => pt.ArticleId);
    b.HasOne(pt => pt.Tag).WithMany(t => t.ArticleTags).HasForeignKey(pt => pt.TagId);
});

modelBuilder.Entity<FollowedPeople>(b =>
{
    b.HasKey(t => new { t.ObserverId, t.TargetId });
    b.HasOne(pt => pt.Observer)
        .WithMany(p => p.Followers)
        .HasForeignKey(pt => pt.ObserverId)
        .OnDelete(DeleteBehavior.Restrict);   // ← Avoid cascade cycles
    b.HasOne(pt => pt.Target)
        .WithMany(t => t.Following)
        .HasForeignKey(pt => pt.TargetId)
        .OnDelete(DeleteBehavior.Restrict);
});
```

---

## How Handlers Query with LINQ

### Example 1: Simple Query (Get Tags)

```csharp
// src/Conduit/Features/Tags/List.cs
public class QueryHandler(ConduitContext context) : IRequestHandler<Query, TagsEnvelope>
{
    public async Task<TagsEnvelope> Handle(Query message, CancellationToken cancellationToken)
    {
        var tags = await context
            .Tags
            .OrderBy(x => x.TagId)
            .AsNoTracking()  // ← Hibernate equivalent: .setHint("org.hibernate.readOnly", true)
            .ToListAsync(cancellationToken);
        return new TagsEnvelope
        {
            Tags = tags?.Select(x => x.TagId ?? string.Empty).ToList() ?? new List<string>(),
        };
    }
}
```

**What LINQ Does Under the Hood:**

```mermaid
flowchart LR
    subgraph "C# LINQ Expression"
        L1["context.Tags
        .OrderBy(x => x.TagId)
        .AsNoTracking()
        .ToListAsync()"]
    end

    subgraph "EF Core LINQ Provider"
        EP["Expression Tree built"]
        EP --> COMP["Compiled to SQL AST"]
        COMP --> GEN["SQL Generated"]
    end

    subgraph "SQL Executed on Database"
        SQL["SELECT t.TagId
        FROM Tags AS t
        ORDER BY t.TagId"]
    end

    L1 --> EP --> COMP --> GEN --> SQL
```

EF Core's LINQ provider translates the expression tree into SQL at runtime. This is fundamentally different from Hibernate's HQL (which is a string-based query language) — LINQ is **type-safe and compile-time-checked**.

The SQL generated for `context.Tags.OrderBy(x => x.TagId).ToListAsync()`:

```sql
SELECT t."TagId"
FROM "Tags" AS t
ORDER BY t."TagId"
```

### Example 2: Query with Includes (Get Article with Related Data)

The `GetAllData()` extension method pre-loads all related entities:

```csharp
// src/Conduit/Features/Articles/ArticleExtensions.cs
public static IQueryable<Article> GetAllData(this DbSet<Article> articles) =>
    articles
        .Include(x => x.Author)            // LEFT JOIN Person
        .Include(x => x.ArticleFavorites)   // LEFT JOIN ArticleFavorites
        .Include(x => x.ArticleTags)        // LEFT JOIN ArticleTags
        .AsNoTracking();
```

This is like Hibernate's `JOIN FETCH` — it ensures all related data is loaded in one round trip:

```sql
SELECT a.*, p.*, af.*, at.*
FROM Articles a
LEFT JOIN Persons p ON a.Author_PersonId = p.PersonId
LEFT JOIN ArticleFavorites af ON a.ArticleId = af.ArticleId
LEFT JOIN ArticleTags at ON a.ArticleId = at.ArticleId
```

### Deferred Execution Visualization

```mermaid
flowchart TD
    subgraph "Query Building (No SQL yet)"
        QB1["context.Articles.GetAllData()"] --> QB2[".Where(tag filter)"]
        QB2 --> QB3[".Where(author filter)"]
        QB3 --> QB4[".OrderByDescending(x.CreatedAt)"]
        QB4 --> QB5[".Skip(offset).Take(limit)"]
        QB5 --> QB6[".AsNoTracking()"]
    end

    subgraph "SQL Execution"
        QB6 --> EXEC["await .ToListAsync()"]
        EXEC --> SQL_GEN["Expression Tree → SQL"]
        SQL_GEN --> DB_RUN["SQL executed on database"]
    end

    subgraph "Result"
        DB_RUN --> RESULT["List&lt;Article&gt; in memory"]
    end
```

### Example 3: Filtered Query with Multiple Predicates

```csharp
// src/Conduit/Features/Articles/List.cs
var queryable = context.Articles.GetAllData();

if (!string.IsNullOrWhiteSpace(message.Tag))
{
    queryable = queryable.Where(x =>
        x.ArticleTags.Select(y => y.TagId).Contains(tag.TagId)
    );
}

if (!string.IsNullOrWhiteSpace(message.Author))
{
    queryable = queryable.Where(x => x.Author == author);
}

var articles = await queryable
    .OrderByDescending(x => x.CreatedAt)
    .Skip(message.Offset ?? 0)    // ← Paging: equivalent to SQL OFFSET
    .Take(message.Limit ?? 20)     // ← Paging: equivalent to SQL LIMIT
    .AsNoTracking()
    .ToListAsync(cancellationToken);
```

**This is deferred execution.** Each `.Where()` builds up the expression tree. The SQL is only generated and executed when `.ToListAsync()` is called. This is equivalent to Hibernate's `CriteriaBuilder` or Spring Data's `Specification` chaining.

### Example 4: Existence Check

```csharp
// src/Conduit/Features/Users/Create.cs
if (await context.Persons.Where(x => x.Username == message.User.Username).AnyAsync(cancellationToken))
{
    throw new RestException(HttpStatusCode.BadRequest, new { Username = Constants.IN_USE });
}
```

Generates: `SELECT CASE WHEN EXISTS (SELECT 1 FROM Persons WHERE Username = @p0) THEN 1 ELSE 0 END`

### Example 5: Finding a Single Entity

```csharp
// src/Conduit/Features/Favorites/Add.cs
var person = await context.Persons.FirstOrDefaultAsync(
    x => x.Username == currentUserAccessor.GetCurrentUsername(),
    cancellationToken
);
```

`FirstOrDefaultAsync` returns `null` if not found (like Hibernate's `session.get()` or `uniqueResult()` with null check). There is also `FirstAsync()` which throws if not found.

---

## AsNoTracking() — Why It Is Used Everywhere

```csharp
.AsNoTracking()
```

In Hibernate terms, this is like setting an entity as **detached** or using a **stateless session**. It tells EF Core: "I am only reading, do not track changes." Benefits:
- **Performance:** No change-tracking overhead.
- **Memory:** No need to keep snapshots of entity state.
- **Intent:** Makes it clear this is a read-only operation.

---

## Database Configuration in Program.cs

```csharp
// src/Conduit/Program.cs
var defaultDatabaseConnectionString = "Filename=realworld.db";
var defaultDatabaseProvider = "sqlite";

builder.Services.AddDbContext<ConduitContext>(options =>
{
    if (databaseProvider.ToLowerInvariant().Trim().Equals("sqlite"))
        options.UseSqlite(connectionString);
    else if (databaseProvider.ToLowerInvariant().Trim().Equals("sqlserver"))
        options.UseSqlServer(connectionString);
});
```

The database is auto-created at startup:

```csharp
using (var scope = app.Services.CreateScope())
{
    scope.ServiceProvider.GetRequiredService<ConduitContext>().Database.EnsureCreated();
}
```

`EnsureCreated()` is like Hibernate's `ddl-auto: create` — it creates the schema if it does not exist. In production you would use EF Core migrations (`dotnet ef migrations add`) instead.

---

**← [Previous: Dependency Injection](./03-Dependency-Injection.md)** • **[Next: CQRS and API Endpoint Flows →](./05-CQRS-and-API-Endpoint-Flows.md)**
