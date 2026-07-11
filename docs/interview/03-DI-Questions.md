# Interview Questions: Dependency Injection

## Beginner

1. **What are the three DI lifetimes in ASP.NET Core and when would you use each?**
   > `AddTransient` — new instance every injection (lightweight, stateless services). `AddScoped` — one instance per HTTP request (DbContext, request-scoped services). `AddSingleton` — one instance for app lifetime (configuration, caching, `IHttpContextAccessor`).

2. **Where are services registered in this project?**
   > In `src/Conduit/ServicesExtensions.cs` via the `AddConduit()` extension method, called from `Program.cs`.

## Intermediate

3. **Why is `IHttpContextAccessor` registered as Singleton while `ICurrentUserAccessor` is Scoped?**
   > `IHttpContextAccessor` is thread-safe and designed to be a singleton — it uses `AsyncLocal` internally to manage per-request context. `ICurrentUserAccessor` is scoped because it depends on the current request's `HttpContext.User` claims, which change per request.

4. **How does MediatR automatically discover and register handlers?**
   > `services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly()))` scans the assembly for all classes implementing `IRequestHandler<,>` and registers them. No manual registration needed for each handler.

## Advanced

5. **What is the difference between `AddTransient<IPipelineBehavior<,>, ValidationPipelineBehavior<,>>` and `AddScoped` for the pipeline behaviors? Why is validation Transient and transaction Scoped?**
   > Validation has no state and can be instantiated fresh each time (Transient). The transaction behavior needs the same `ConduitContext` instance that the handler uses, so it must be Scoped — same instance per request. A Scoped behavior shares the same DbContext as the handler, ensuring the transaction wraps the handler's operations.

6. **How would you replace the hardcoded JWT signing key with a configuration-driven approach?**
   > Register `IConfiguration` and read `builder.Configuration["Jwt:SigningKey"]` in `ServicesExtensions.cs`. Use environment variables via `appsettings.json` or Azure Key Vault.

---

**← [Previous: Middleware Questions](./02-Middleware-Questions.md)** • **[Next: EF Core & LINQ Questions →](./04-EFCore-Questions.md)**
