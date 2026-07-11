# Interview Questions: Pipeline & Middleware

## Beginner

1. **What is middleware in ASP.NET Core?**
   > Middleware are components that form the request pipeline. Each middleware can process the request, pass it to the next middleware, and process the response on the way back. They are analogous to Servlet Filters or Spring HandlerInterceptors.

2. **What is the order of middleware in this project?**
   > ErrorHandlingMiddleware → CORS → Authentication → MVC. The error middleware must be first to catch all exceptions.

## Intermediate

3. **Why does `ErrorHandlingMiddleware` need to be registered first?**
   > Because it wraps the entire pipeline in a try/catch. If it were after CORS or Authentication, exceptions from those middlewares would not be caught and would result in ASP.NET's default error page (HTML) instead of a JSON error response.

4. **What pattern does `ErrorHandlingMiddleware` use for known vs. unknown errors?**
   > It checks if the exception is a `RestException`. If so, it uses the exception's `Code` (HttpStatusCode) and `Errors` object to build the JSON response. If it's an unknown exception, it returns a 500 Internal Server Error with a generic message.

## Advanced

5. **How would you add request logging to the pipeline?**
   > Create a middleware class that calls `await next(context)`, wrapping it with `Stopwatch` start/stop and logging the method, path, status code, and duration. Register it before `UseMvc()`.

6. **Why does the JWT middleware use `OnMessageReceived` instead of the default `Bearer` scheme?**
   > The RealWorld API spec requires `Authorization: Token <jwt>` (with "Token" prefix, not "Bearer"). The `OnMessageReceived` event intercepts the header, strips the "Token " prefix, and sets `context.Token` so the standard JWT middleware can validate the token.

---

**← [Previous: Architecture Questions](./01-Architecture-Questions.md)** • **[Next: Dependency Injection Questions →](./03-DI-Questions.md)**
