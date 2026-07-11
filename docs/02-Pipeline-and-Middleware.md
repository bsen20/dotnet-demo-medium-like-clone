# Pipeline and Middleware

## What Is the ASP.NET Core Request Pipeline?

Every HTTP request that hits your application flows through a **pipeline** of components called **middleware**. Think of middleware as a chain of `Filter` / `Interceptor` classes in Spring, but more fundamental — they are the entire request-processing mechanism.

The pipeline is defined in `Program.cs` using `app.Use*` and `app.Run*` calls.

---

## The Full Pipeline in This Project

Request flows through middleware in registration order — like a stack of Russian dolls:

```mermaid
flowchart TD
    subgraph "HTTP Request Pipeline"
        direction TB
        REQ(["HTTP Request"]) --> ERR

        subgraph "1. Error Handling"
            ERR["ErrorHandlingMiddleware"] --> |"try { await next() }"| CORS
        end

        subgraph "2. CORS"
            CORS["UseCors()"] --> AUTH
        end

        subgraph "3. Authentication"
            AUTH["UseAuthentication()"] --> |"JWT Bearer Validation"| MVC
        end

        subgraph "4. MVC Routing"
            direction TB
            MVC["UseMvc()"] --> FILTER
            FILTER["ValidatorActionFilter (ModelState)"] --> MEDIATR_PIPE
        end

        subgraph "5. MediatR Pipeline (inside handler)"
            direction TB
            MEDIATR_PIPE["ValidationPipelineBehavior"] --> TRANS
            TRANS["DBContextTransactionPipelineBehavior"] --> HDL
            HDL["Handler (business logic)"]
        end
    end

    HDL --> RESP(["HTTP Response"])
    ERR --> |"catch (Exception)"| ERR_HANDLE["HandleExceptionAsync
    ── RestException → status code
    ── Unknown → 500"]

    style REQ fill:#4a9eff,color:#fff
    style RESP fill:#4a9eff,color:#fff
    style ERR_HANDLE fill:#ff6b6b,color:#fff
```

### Middleware Execution Order (from Program.cs)

```csharp
// Registration order = execution order on request, reverse on response
app.UseMiddleware<ErrorHandlingMiddleware>();   // 1st: wraps ALL in try/catch
app.UseCors(...);                                // 2nd: CORS headers
app.UseAuthentication();                         // 3rd: JWT validation
app.UseMvc();                                    // 4th: routing → controller → handler
```

---

## Program.cs — The Pipeline Definition

```csharp
// src/Conduit/Program.cs

var builder = WebApplication.CreateBuilder(args);

// ... configure services (DbContext, MVC, Swagger, DI) ...

var app = builder.Build();

// ### MIDDLEWARE (in order) ###

// 1. Error handling — must be FIRST to catch all exceptions
app.UseMiddleware<ErrorHandlingMiddleware>();

// 2. CORS — allow any origin (for development)
app.UseCors(x => x.AllowAnyOrigin().AllowAnyHeader().AllowAnyMethod());

// 3. Authentication — validates the JWT on every request
app.UseAuthentication();

// 4. MVC routing — dispatches to controllers
app.UseMvc();

// 5. Swagger — serves API docs
app.UseSwagger();
app.UseSwaggerUI();
```

### Why This Order Matters

Middleware executes in **registration order** on the way in, and **reverse order** on the way out (like a stack of Russian dolls). `ErrorHandlingMiddleware` must be first so it wraps **everything** — including CORS, authentication, and MVC — inside its `try/catch`.

---

## ErrorHandlingMiddleware (Global Exception Handler)

Analogous to `@ControllerAdvice` + `@ExceptionHandler` in Spring.

```mermaid
flowchart TD
    subgraph "Error Handling Flow"
        direction TB
        REQ(["Request enters middleware"]) --> INVOKE

        subgraph "Invoke Method"
            INVOKE["await next(context)"] --> |"Success"| OK(("Response returned"))
            INVOKE --> |"Exception thrown"| CATCH["catch (Exception ex)"]
        end

        CATCH --> SWITCH{"exception type?"}

        SWITCH --> |"RestException"| REST["context.Response.StatusCode = re.Code
        Serialize(re.Errors)"]
        SWITCH --> |"Other Exception"| GEN["context.Response.StatusCode = 500
        Log error
        Serialize('Internal server error')"]

        REST --> WRITE["context.Response.ContentType = 'application/json'
        await context.Response.WriteAsync(result)"]
        GEN --> WRITE
    end

    style REQ fill:#4a9eff,color:#fff
    style OK fill:#51cf66,color:#fff
    style SWITCH fill:#ffd43b
    style REST fill:#ff6b6b,color:#fff
    style GEN fill:#ff6b6b,color:#fff
```

```csharp
// src/Conduit/Infrastructure/Errors/ErrorHandlingMiddleware.cs

public class ErrorHandlingMiddleware(RequestDelegate next, ...)
{
    public async Task Invoke(HttpContext context)
    {
        try
        {
            await next(context);    // call the next middleware
        }
        catch (Exception ex)
        {
            await HandleExceptionAsync(context, ex, logger, localizer);
        }
    }

    private static async Task HandleExceptionAsync(HttpContext context, Exception exception, ...)
    {
        switch (exception)
        {
            case RestException re:
                // Known error — use its status code and error object
                context.Response.StatusCode = (int)re.Code;
                result = JsonSerializer.Serialize(new { errors = re.Errors });
                break;
            default:
                // Unknown error — 500 Internal Server Error
                context.Response.StatusCode = 500;
                result = JsonSerializer.Serialize(new { errors = "Internal server error" });
                break;
        }
        context.Response.ContentType = "application/json";
        await context.Response.WriteAsync(result);
    }
}
```

**How Handlers Throw Errors:**

Throughout the codebase, handlers throw `RestException` when something goes wrong:

```csharp
// src/Conduit/Features/Articles/Details.cs
if (article == null)
{
    throw new RestException(HttpStatusCode.NotFound, new { Article = Constants.NOT_FOUND });
}
```

This creates a consistent JSON error response:

```json
{ "errors": { "Article": "not found" } }
```

### How the JWT Middleware Validates Tokens

```mermaid
flowchart LR
    subgraph "JWT Validation Flow"
        direction TB
        REQ2(["Request with Authorization header"]) --> JWT_MW

        JWT_MW["JwtBearerMiddleware"] --> EVENT["OnMessageReceived event"]
        EVENT --> CHECK{"Starts with
        'Token '?"}
        CHECK -->|"Yes"| STRIP["Strip 'Token ' prefix
        set context.Token"]
        CHECK -->|"No"| SKIP["Use default Bearer scheme"]

        STRIP --> VALIDATE["TokenValidationParameters"]
        SKIP --> VALIDATE

        subgraph Validations
            V1["ValidateIssuerSigningKey = true"]
            V2["ValidateIssuer = true"]
            V3["ValidateAudience = true"]
            V4["ValidateLifetime = true"]
            V5["ClockSkew = TimeSpan.Zero"]
        end

        VALIDATE --> V1 --> V2 --> V3 --> V4 --> V5
        V5 -->|"Valid token"| PRINCIPAL["Create ClaimsPrincipal
        Set HttpContext.User"]
        V5 -->|"Invalid/expired"| 401("401 Unauthorized")
    end

    style REQ2 fill:#4a9eff,color:#fff
    style 401 fill:#ff6b6b,color:#fff
    style PRINCIPAL fill:#51cf66,color:#fff

---

## RestException — The Custom Exception

```csharp
// src/Conduit/Infrastructure/Errors/RestException.cs
public class RestException(HttpStatusCode code, object? errors = null) : Exception
{
    public object? Errors { get; } = errors;
    public HttpStatusCode Code { get; } = code;
}
```

Primary constructor automatically creates properties `Code` and `Errors`. This is a C# 12 feature — the constructor parameter `code` is both a parameter **and** the property initializer.

---

## Authentication Middleware

```csharp
// in Program.cs
app.UseAuthentication();
```

This activates the JWT Bearer authentication configured in `ServicesExtensions.cs`:

```csharp
// src/Conduit/ServicesExtensions.cs
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = tokenValidationParameters;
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
    });
```

The RealWorld spec expects `Authorization: Token <jwt>` (not the standard `Bearer <jwt>`). The `OnMessageReceived` event translates this custom scheme.

---

## Spring/Hibernate Analogy

| Spring Concept                | .NET Equivalent in This Project          |
| ----------------------------- | ---------------------------------------- |
| `WebMvcConfigurer`            | `Program.cs` configuration                |
| `@ControllerAdvice`           | `ErrorHandlingMiddleware`                 |
| `ResponseEntityExceptionHandler` | `RestException` + middleware `catch`    |
| `Filter` / `HandlerInterceptor` | Middleware                               |
| `SecurityFilterChain`         | `app.UseAuthentication()` + JWT config    |
| `DispatcherServlet`           | `app.UseMvc()`                            |

---

**← [Previous: Architecture and Vertical Slices](./01-Architecture-and-Vertical-Slices.md)** • **[Next: Dependency Injection →](./03-Dependency-Injection.md)**
