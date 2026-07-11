# Interview Questions: Validation & Mapping

## Beginner

1. **What is FluentValidation and how does it differ from data annotations?**
   > FluentValidation uses a fluent API (`.RuleFor(x => x.Name).NotNull().NotEmpty()`) in separate validator classes instead of attributes on the model (`[Required]`, `[StringLength]`). This keeps models clean and allows more complex validation rules (conditional, cross-field, custom).

2. **What does AutoMapper do in this project?**
   > It automatically maps properties from domain entities (e.g., `Person`) to response DTOs (e.g., `User` or `Profile`). Properties with the same name and type are copied automatically.

## Intermediate

3. **How does the `ValidationPipelineBehavior` intercept requests before they reach the handler?**
   > It implements `IPipelineBehavior<TRequest, TResponse>`. When MediatR sends a request, it first passes through `ValidationPipelineBehavior.Handle()`, which runs all registered validators. If any fail, a `ValidationException` is thrown and the handler (`next()`) is never called.

4. **Why are there two validation mechanisms: `ValidatorActionFilter` and `ValidationPipelineBehavior`?**
   > `ValidatorActionFilter` validates ASP.NET model binding (wrong JSON structure, missing required properties at the HTTP level). `ValidationPipelineBehavior` validates business rules (null/empty title, etc.). The filter returns 422, the pipeline behavior returns 400 via the error middleware.

## Advanced

5. **What is the difference between `MemberList.None` and not specifying any member list in AutoMapper?**
   > `MemberList.None` tells AutoMapper: "Map only source properties that have matching destination properties; do not validate that all destination members are mapped." This is useful when destination properties like `Token` are set manually after mapping. Without this, AutoMapper would warn about unmapped destination members.

6. **How would you add cross-field validation (e.g., "start date must be before end date") with FluentValidation?**
   > Use `RuleFor(x => x.StartDate).LessThan(x => x.EndDate)`. FluentValidation supports cross-property validation directly in the `AbstractValidator<T>` class. You can also use `.Must()` for custom validation logic.

---

**← [Previous: CQRS Questions](./05-CQRS-Questions.md)** • **[Next: Security Questions →](./07-Security-Questions.md)**
