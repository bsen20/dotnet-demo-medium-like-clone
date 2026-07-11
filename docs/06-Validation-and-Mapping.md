# Validation and Mapping

## FluentValidation: Declarative Validation

FluentValidation is a library for building strongly-typed validation rules. It is the .NET equivalent of `jakarta.validation` (`@NotNull`, `@Size`, etc.) but uses a **fluent API** instead of annotations.

### How Validators Are Defined

Each Command/Query in the codebase has a corresponding validator class:

```csharp
// src/Conduit/Features/Users/Create.cs
public record Command(UserData User) : IRequest<UserEnvelope>;

public class CommandValidator : AbstractValidator<Command>
{
    public CommandValidator()
    {
        RuleFor(x => x.User.Username).NotNull().NotEmpty();
        RuleFor(x => x.User.Email).NotNull().NotEmpty();
        RuleFor(x => x.User.Password).NotNull().NotEmpty();
    }
}
```

Compare to Spring Boot with Jakarta Validation:

```java
// Spring equivalent
public record CreateUserCommand(
    @NotNull String username,
    @NotNull String email,
    @NotNull String password
) {}
```

The difference is that FluentValidation is more expressive (nested property validation, conditional rules, custom logic) and is defined as **separate classes** rather than annotations on the model itself.

### Nested Validators

`Create.cs` demonstrates nested validation:

```csharp
// src/Conduit/Features/Articles/Create.cs
public class ArticleData
{
    public string? Title { get; init; }
    public string? Description { get; init; }
    public string? Body { get; init; }
    public string[]? TagList { get; init; }
}

public class ArticleDataValidator : AbstractValidator<ArticleData>
{
    public ArticleDataValidator()
    {
        RuleFor(x => x.Title).NotNull().NotEmpty();
        RuleFor(x => x.Description).NotNull().NotEmpty();
        RuleFor(x => x.Body).NotNull().NotEmpty();
    }
}

public record Command(ArticleData Article) : IRequest<ArticleEnvelope>;

public class CommandValidator : AbstractValidator<Command>
{
    public CommandValidator() =>
        RuleFor(x => x.Article).NotNull().SetValidator(new ArticleDataValidator());
}
```

The `SetValidator()` call nests validation — the `CommandValidator` validates that `Article` is not null, then delegates to `ArticleDataValidator` for the property-level rules.

---

## Validation Flow: Two Layers

```mermaid
flowchart TD
    subgraph "Layer 1: ASP.NET Model Binding"
        REQ(["HTTP Request"]) --> MB["Model Binding
        (JSON → Command object)"]
        MB --> |"Binding fails"| VAF["ValidatorActionFilter
        returns 422 Unprocessable Entity"]
        MB --> |"Binding succeeds"| CMD["Command object created"]
    end

    subgraph "Layer 2: FluentValidation (MediatR Pipeline)"
        CMD --> MEDIATR["mediator.Send(command)"]
        MEDIATR --> VPB["ValidationPipelineBehavior"]

        VPB --> VAL["Find all IValidator&lt;TRequest&gt;
        from DI container"]
        VAL --> RUN["Run each validator"]

        RUN --> CHECK{"Any failures?"}
        CHECK -->|"Yes"| THROW["throw ValidationException"]
        CHECK -->|"No"| NEXT["await next()
        → handler executes"]

        THROW --> CATCH["ErrorHandlingMiddleware catches
        returns 400 Bad Request"]
    end

    VAF --> JSON422["JSON: { errors: {...} }"]
    CATCH --> JSON400["JSON: { errors: {...} }"]

    style VAF fill:#fff3e0,stroke:#ff9800
    style VPB fill:#e3f2fd,stroke:#1976d2
    style THROW fill:#ffebee,stroke:#f44336
    style NEXT fill:#e8f5e9,stroke:#4caf50
```

## The Validation PipelineBehavior

Validators are automatically discovered and executed via MediatR's pipeline:

```csharp
// src/Conduit/Infrastructure/ValidationPipelineBehavior.cs
public class ValidationPipelineBehavior<TRequest, TResponse>(
    IEnumerable<IValidator<TRequest>> validators
) : IPipelineBehavior<TRequest, TResponse>
{
    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken
    )
    {
        var failures = _validators
            .Select(v => v.Validate(context))
            .SelectMany(result => result.Errors)
            .Where(f => f != null)
            .ToList();

        if (failures.Count != 0)
            throw new ValidationException(failures);

        return await next();
    }
}
```

**Key points:**
- `IEnumerable<IValidator<TRequest>>` — the DI container injects **all** validators for `TRequest`. If you define `CommandValidator : AbstractValidator<Command>`, the container finds it automatically.
- `SelectMany` flattens validation errors from multiple validators.
- If any failures exist, `ValidationException` is thrown **before** the handler executes.
- The behavior is registered as `AddTransient` because validators have no state.

### Registration

```csharp
// src/Conduit/ServicesExtensions.cs
services.AddValidatorsFromAssemblyContaining<Details.QueryValidator>();
```

This scans the assembly for any class that extends `AbstractValidator<>` and registers them in the DI container.

---

## ValidatorActionFilter (ASP.NET ModelState Validation)

In addition to FluentValidation, the project registers an **action filter** for ASP.NET's built-in model binding validation:

```csharp
// src/Conduit/Infrastructure/ValidatorActionFilter.cs
public class ValidatorActionFilter : IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext filterContext)
    {
        if (!filterContext.ModelState.IsValid)
        {
            var errors = new Dictionary<string, string[]>();
            foreach (var valuePair in filterContext.ModelState)
            {
                errors.Add(valuePair.Key, [.. valuePair.Value.Errors.Select(x => x.ErrorMessage)]);
            }
            var result = JsonSerializer.Serialize(new { errors });
            filterContext.HttpContext.Response.StatusCode = 422;
            filterContext.Result = new ContentResult { Content = result, ContentType = "application/json" };
        }
    }
}
```

Registered in `Program.cs`:

```csharp
// src/Conduit/Program.cs
builder.Services.AddMvc(opt =>
{
    opt.Filters.Add<ValidatorActionFilter>();
    // ...
});
```

**Two layers of validation:**
1. **ValidatorActionFilter** — validates model binding (e.g., wrong JSON structure, type mismatches). Returns **422 Unprocessable Entity**.
2. **ValidationPipelineBehavior** — validates business rules via FluentValidation. Throws `ValidationException` which is caught by `ErrorHandlingMiddleware`.

---

## AutoMapper: Entity → DTO Mapping

AutoMapper is like Spring's `ModelMapper` or manual `BeanUtils.copyProperties()`. It automatically maps properties from source to destination based on **naming conventions**.

```mermaid
flowchart LR
    subgraph Source["Domain Entity (Person)"]
        P1["PersonId (int)"]
        P2["Username (string)"]
        P3["Email (string)"]
        P4["Bio (string)"]
        P5["Image (string)"]
        P6["Hash (byte[])"]
        P7["Salt (byte[])"]
    end

    subgraph Dest1["API DTO (User)"]
        U1["Username (string) ✓"]
        U2["Email (string) ✓"]
        U3["Bio (string) ✓"]
        U4["Image (string) ✓"]
        U5["Token (string) ← set manually"]
    end

    subgraph Dest2["API DTO (Profile)"]
        PR1["Username (string) ✓"]
        PR2["Bio (string) ✓"]
        PR3["Image (string) ✓"]
        PR4["IsFollowed (bool) ← computed"]
    end

    P2 --> U1
    P3 --> U2
    P4 --> U3
    P5 --> U4
    P1 -.-x|"[JsonIgnore]
    No matching dest"| X1[" "]
    P6 -.-x|"[JsonIgnore]
    No matching dest"| X2[" "]
    P7 -.-x|"[JsonIgnore]
    No matching dest"| X3[" "]

    P2 --> PR1
    P4 --> PR2
    P5 --> PR3

    style P6 fill:#ffebee,stroke:#f44336
    style P7 fill:#ffebee,stroke:#f44336
    style U5 fill:#fff3e0,stroke:#ff9800
    style PR4 fill:#fff3e0,stroke:#ff9800
```

### Why AutoMapper?

The project uses **different models** at different layers:

| Layer       | Model                         | Purpose                                |
| ----------- | ----------------------------- | -------------------------------------- |
| Domain      | `Person` (has Hash, Salt...)  | Database entity (internal)             |
| Features    | `User` (Username, Email, Bio) | API response (safe for external use)   |
| Features    | `Profile` (Username, Bio, Image, IsFollowed) | Profile API response |

AutoMapper maps `Person → User` and `Person → Profile`, automatically copying `Username`, `Email`, `Bio`, and `Image` while skipping `Hash`/`Salt` (which have no matching destination property).

### Mapping Profiles

```csharp
// src/Conduit/Features/Users/MappingProfile.cs
public class MappingProfile : Profile
{
    public MappingProfile() => CreateMap<Domain.Person, User>(MemberList.None);
}

// src/Conduit/Features/Profiles/MappingProfile.cs
public class MappingProfile : AutoMapper.Profile
{
    public MappingProfile() => CreateMap<Domain.Person, Profile>(MemberList.None);
}
```

`MemberList.None` means "do not validate that all destination members are mapped" — useful when properties like `Token` (in `User`) are set manually after mapping, not from the source.

### Registration

```csharp
// src/Conduit/ServicesExtensions.cs
services.AddAutoMapper(cfg => cfg.AddMaps(typeof(Program)));
```

`AddMaps(typeof(Program))` scans the assembly containing `Program.cs` for any class that inherits from `AutoMapper.Profile` and registers them.

### Usage in Handlers

```csharp
// src/Conduit/Features/Users/Create.cs
public class Handler(..., IMapper mapper) : IRequestHandler<Command, UserEnvelope>
{
    public async Task<UserEnvelope> Handle(Command message, CancellationToken cancellationToken)
    {
        // ... create Person entity ...

        var user = mapper.Map<Person, User>(person);    // ← AutoMapper
        user.Token = jwtTokenGenerator.CreateToken(person.Username!);  // ← Set manually
        return new UserEnvelope(user);
    }
}
```

The `IMapper` is injected via constructor. After mapping, `Token` is set separately because it is computed (generated JWT), not stored in the database.

---

## Spring/Hibernate Analogy

| Spring Concept                    | .NET Equivalent in This Project       |
| --------------------------------- | ------------------------------------- |
| `@Valid` + `BindingResult`        | FluentValidation + ValidatorActionFilter |
| `jakarta.validation` annotations  | FluentValidation `AbstractValidator`   |
| `MethodValidationPostProcessor`   | `ValidationPipelineBehavior`           |
| `ModelMapper` / `MapStruct`       | AutoMapper                             |
| `@Mapper(componentModel = "spring")` | `MappingProfile : Profile`         |
| `@ExceptionHandler(MethodArgumentNotValidException.class)` | `ErrorHandlingMiddleware` catch |

---

**← [Previous: CQRS and API Endpoint Flows](./05-CQRS-and-API-Endpoint-Flows.md)** • **[Next: Security and JWT →](./07-Security-and-JWT.md)**
