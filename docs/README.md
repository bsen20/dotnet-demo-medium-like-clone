# RealWorld Conduit API — Documentation Suite

## What Is the RealWorld App?

This project is a **Medium.com clone** called **Conduit**, built with ASP.NET Core. It is part of the [RealWorld](https://github.com/gothinkster/realworld) project — a spec that requires the exact same API from every backend framework so you can compare them side-by-side.

### Business Domain

The application manages six core domain concepts:

| Concept       | Description                                                        |
| ------------- | ------------------------------------------------------------------ |
| **Users**     | Registration, login, profile editing, JWT-based authentication.    |
| **Articles**  | CRUD with slugs, body, description, tags, favoriting.              |
| **Tags**      | Simple string labels attached to articles (many-to-many).          |
| **Comments**  | Belong to articles, created by authenticated users.                |
| **Favorites** | A user can favorite/unfavorite an article (many-to-many).          |
| **Followers** | A user can follow/unfollow another user (self-referencing).        |

```mermaid
erDiagram
    User ||--o{ Article : authors
    User ||--o{ Comment : writes
    User ||--o{ ArticleFavorite : favorites
    User ||--o{ FollowedPeople : "follows (observer)"
    User ||--o{ FollowedPeople : "followed by (target)"
    Article ||--o{ Comment : contains
    Article ||--o{ ArticleTag : tagged-with
    Article ||--o{ ArticleFavorite : "favorited-by"
    Tag ||--o{ ArticleTag : "used-in"
    ArticleTag }|--|| Article : ""
    ArticleTag }|--|| Tag : ""
    ArticleFavorite }|--|| Article : ""
    ArticleFavorite }|--|| User : ""
    FollowedPeople }|--|| User : observer
    FollowedPeople }|--|| User : target
```

The full API spec is documented via Swagger at `/swagger` when running.

---

## Documentation Map

This suite is intended for developers coming from **Java/Spring/Hibernate** who are learning .NET. Each doc explains the "How" **and** the "Why", includes real code snippets from this repository, and draws analogies to Spring/Hibernate where useful.

| #  | Document                                                                  | What It Covers                                                 |
| -- | ------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 1  | [Architecture and Vertical Slices](./01-Architecture-and-Vertical-Slices.md) | Folder layout, feature folders vs. layered architecture        |
| 2  | [Pipeline and Middleware](./02-Pipeline-and-Middleware.md)                   | The HTTP request pipeline, middleware stack, error handling    |
| 3  | [Dependency Injection](./03-Dependency-Injection.md)                        | .NET DI container, `AddScoped`/`AddTransient`, registration    |
| 4  | [EF Core and LINQ](./04-EF-Core-and-LINQ.md)                                | Entity Framework Core, DbContext, LINQ queries                 |
| 5  | [CQRS and API Endpoint Flows](./05-CQRS-and-API-Endpoint-Flows.md)          | MediatR, Create Article deep-dive, Get Article deep-dive       |
| 6  | [Validation and Mapping](./06-Validation-and-Mapping.md)                    | FluentValidation pipeline behavior, AutoMapper profiles        |
| 7  | [Security and JWT](./07-Security-and-JWT.md)                                | Token generation, validation, `ICurrentUserAccessor`           |
|    | [Interview Questions](./interview/)                                          | Deep-dive questions to test your understanding                 |
|    | **Extra**                                                                   |                                                                 |
| E1 | [Trace a Request Live](./extra/trace-a-request-live.md)                     | Instrumented logging guide to watch every pipeline stage        |
| E2 | [API Endpoint Map](./extra/api-endpoint-map.md)                             | Every endpoint mapped to controller, handler, SQL              |
| E3 | [Java ↔ .NET Cheatsheet](./extra/java-dotnet-cheatsheet.md)                 | 50+ concept translations with code references                  |
| E4 | [Architecture Decisions](./extra/architecture-decisions.md)                 | Why each library was chosen (ADR format)                       |

### Quick Start Reading Order

1. Start with **Architecture** — understand the folder layout.
2. Read **Pipeline and Middleware** — understand how a request enters the app.
3. Read **Dependency Injection** — understand how objects are wired together.
4. Read **EF Core and LINQ** — understand data access.
5. Read **CQRS and API Endpoint Flows** — understand the core pattern that ties everything together.
6. Read **Validation and Mapping** and **Security** — understand cross-cutting concerns.

---

## Repository Layout

```
src/Conduit/
├── Program.cs                     # Application entry point
├── ServicesExtensions.cs          # DI registrations + JWT config
├── Domain/                        # EF Core entities (plain objects)
├── Infrastructure/                # Cross-cutting: DbContext, Security, Errors
│   ├── ConduitContext.cs          # The DbContext (like Hibernate SessionFactory)
│   ├── CurrentUserAccessor.cs     # Resolves the current user from HttpContext
│   ├── Security/                  # JWT + password hashing
│   └── Errors/                    # Custom exception + middleware
└── Features/                      # Vertical slices — organized by feature!
    ├── Articles/                  # Create, Details, Edit, Delete, List
    ├── Comments/                  # Create, Delete, List
    ├── Users/                     # Create, Login, Edit, Details
    ├── Profiles/                  # Details (profile reader)
    ├── Favorites/                 # Add, Delete
    ├── Followers/                 # Add, Delete
    └── Tags/                      # List
```
