# Trace a Request Live — Instrumented Logging Walkthrough

This guide shows you exactly how to add structured logging at every stage of the request pipeline so you can watch a single request flow through the entire application in real time. **Follow the instructions below to modify your local copy** — the console output examples show what you will see.

---

## What You Will See

After adding these log lines, hitting `POST /articles` will produce console output like:

```
09:00:01 [INF] → INBOUND: POST /articles
09:00:01 [INF]   ├─ ErrorHandlingMiddleware: enter
09:00:01 [INF]   ├─ UseCors: enter
09:00:01 [INF]   ├─ UseAuthentication: enter
09:00:01 [INF]   │  └─ JWT validated for user: john_doe
09:00:01 [INF]   ├─ [Authorize] check passed
09:00:01 [INF]   ├─ Routing: Conduit.Features.Articles.ArticlesController.Create
09:00:01 [INF]   ├─ MediatR: Dispatching Create.Command
09:00:01 [INF]   │  ├─ ValidationPipelineBehavior: running 1 validator(s)
09:00:01 [INF]   │  │  └─ ArticleDataValidator: Title, Description, Body OK
09:00:01 [INF]   │  ├─ DBContextTransactionPipelineBehavior: BEGIN TRANSACTION
09:00:01 [INF]   │  ├─ Handler: Create.Handler.Handle
09:00:01 [INF]   │  │  ├─ Query: SELECT * FROM Persons WHERE Username = @p0
09:00:01 [INF]   │  │  ├─ Query: SELECT * FROM Tags WHERE TagId = @p0
09:00:01 [INF]   │  │  └─ INSERT INTO Articles (...) VALUES (...)
09:00:01 [INF]   │  └─ DBContextTransactionPipelineBehavior: COMMIT
09:00:01 [INF]   └─ OUTBOUND: 200 OK (342ms)
```

---

## Step 1: Add a Logging Middleware

Insert this **before** `ErrorHandlingMiddleware` in `Program.cs` to log every request/response:

```csharp
// Add AFTER app = builder.Build(), BEFORE app.UseMiddleware<ErrorHandlingMiddleware>()
app.Use(async (context, next) =>
{
    var sw = Stopwatch.StartNew();
    var logger = context.RequestServices.GetRequiredService<ILogger<Program>>();

    Log.Information("→ INBOUND: {Method} {Path}", context.Request.Method, context.Request.Path);

    try
    {
        await next();

        sw.Stop();
        Log.Information("← OUTBOUND: {StatusCode} ({Elapsed}ms)",
            context.Response.StatusCode, sw.ElapsedMilliseconds);
    }
    catch (Exception ex)
    {
        sw.Stop();
        Log.Warning("✕ EXCEPTION: {Type} ({Elapsed}ms): {Message}",
            ex.GetType().Name, sw.ElapsedMilliseconds, ex.Message);
        throw; // let ErrorHandlingMiddleware handle it
    }
});
```

## Step 2: Add Logging to ErrorHandlingMiddleware

In `src/Conduit/Infrastructure/Errors/ErrorHandlingMiddleware.cs`, add a log line inside `HandleExceptionAsync`:

```csharp
// Inside the `case RestException re:` block, before setting response:
logger.LogInformation("  └─ RestException: {Code} {Errors}", re.Code, JsonSerializer.Serialize(re.Errors));

// Inside the `default:` block, before setting response:
logger.LogInformation("  └─ Unhandled exception: {Type}", exception.GetType().Name);
```

## Step 3: Add Logging to ValidationPipelineBehavior

In `src/Conduit/Infrastructure/ValidationPipelineBehavior.cs`, add at the start of `Handle`:

```csharp
// Before validation runs:
Log.Information("  ├─ ValidationPipelineBehavior: running {Count} validator(s) for {Type}",
    _validators.Count, typeof(TRequest).Name);

// After validation passes, before `return await next()`:
Log.Information("  │  └─ Validation passed for {Type}", typeof(TRequest).Name);
```

## Step 4: Add Logging to TransactionPipelineBehavior

In `src/Conduit/Infrastructure/DBContextTransactionPipelineBehavior.cs`:

```csharp
// Before BeginTransaction:
Log.Information("  ├─ DBContextTransactionPipelineBehavior: BEGIN TRANSACTION");

// After CommitTransaction:
Log.Information("  │  └─ DBContextTransactionPipelineBehavior: COMMIT");

// In the catch block, before RollbackTransaction:
Log.Warning("  │  └─ DBContextTransactionPipelineBehavior: ROLLBACK");
```

## Step 5: Enable EF Core SQL Logging

In `Program.cs`, inside the `AddDbContext` options lambda, add:

```csharp
options.LogTo(
    message => Log.Information("  │  │  ├─ {Sql}", message),
    LogLevel.Information
);
```

## Step 6: Enable Minimal Logging in appsettings.json

Create or update `appsettings.Development.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Warning"
    }
  }
}
```

---

## How to Test

```bash
# Start the server
dotnet run --project src/Conduit

# In another terminal — register a user
curl -X POST http://localhost:5000/users \
  -H "Content-Type: application/json" \
  -d '{"user":{"username":"john","email":"john@test.com","password":"secret"}}'

# Then create an article
TOKEN="<copy token from registration response>"
curl -X POST http://localhost:5000/articles \
  -H "Content-Type: application/json" \
  -H "Authorization: Token $TOKEN" \
  -d '{"article":{"title":"How to .NET","description":"A guide","body":"Content here...","tagList":["dotnet"]}}'
```

Watch the console as each request flows through — every middleware, behavior, and SQL query will appear in real time.

---

**← [Back to Documentation Home](../README.md)** • **[Next: API Endpoint Map →](./api-endpoint-map.md)**
