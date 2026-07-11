# Interview Questions: CQRS & MediatR

## Beginner

1. **What is CQRS? How does this project implement it?**
   > CQRS separates Commands (writes) from Queries (reads). Commands implement `IRequest<T>` and change state. Queries implement `IRequest<T>` and return data. MediatR dispatches both through the same pipeline but with different behaviors.

2. **What is MediatR and why is it used?**
   > MediatR is an in-process message bus that decouples the sender (Controller) from the handler (Handler). The Controller sends a `Command` or `Query` via `mediator.Send()` and has no knowledge of which class handles it. This keeps controllers thin (5-10 lines) and handlers focused on one thing.

## Intermediate

3. **Trace the full flow of creating an article from HTTP request to database.**
   > 1) HTTP POST → 2) ErrorHandlingMiddleware → 3) CORS → 4) JWT Authentication → 5) MVC routing to `ArticlesController.Create()` → 6) `mediator.Send(command)` → 7) ValidationPipelineBehavior runs validators → 8) DBContextTransactionPipelineBehavior begins transaction → 9) Handler runs (finds author, creates tags, creates article, saves) → 10) Transaction commits → 11) Response returned.

4. **What is the role of `CancellationToken` in every MediatR handler?**
   > It allows cooperative cancellation of long-running requests. If the client disconnects, ASP.NET Core signals the cancellation token, and the handler can stop processing. Every EF Core async method accepts `CancellationToken` to abort the SQL query.

## Advanced

5. **How does the `DBContextTransactionPipelineBehavior` relate to Spring's `@Transactional`?**
   > Both wrap database operations in a transaction with automatic rollback on any exception. The pipeline behavior calls `context.BeginTransaction()` before the handler and `context.CommitTransaction()` after. If the handler throws an exception, the catch block calls `context.RollbackTransaction()` and re-throws.

6. **Can you create a custom MediatR pipeline behavior? What would you implement and how?**
   > Implement `IPipelineBehavior<TRequest, TResponse>` with a `Handle` method that calls `await next()`. Register it in DI. Examples: logging behavior (log request/response), caching behavior (return cached response for queries), audit behavior (log who changed what). Register with `services.AddTransient(typeof(IPipelineBehavior<,>), typeof(MyBehavior<,>))`.

---

**← [Previous: EF Core Questions](./04-EFCore-Questions.md)** • **[Next: Validation & Mapping Questions →](./06-Validation-Mapping-Questions.md)**
