Act as an Expert .NET Enterprise Architect and Technical Mentor. I am a developer with experience in robust backend frameworks (like Java, Spring, and Hibernate) but I am completely new to .NET.

I am studying the `gothinkster/aspnetcore-realworld-example-app` repository. I want you to generate a comprehensive, interconnected documentation suite inside a new `docs/` directory. The goal is to explain how this specific project works, focusing heavily on the business domain, architecture, and exact API endpoint flows.

Please generate the content for the following markdown files. For every concept, explain the "How" and the "Why", provide practical code snippets from this repository, and include exact file paths/links to the source code. Draw analogies to Spring/Hibernate where it makes the learning curve easier.

Here is the exact file structure and content requirements you must generate:

### 1. `docs/README.md`

- Act as the central hub and table of contents.
- Explain the "RealWorld" Business Domain (It is a Medium.com clone with Users, Articles, Tags, Comments, and Favorites).
- Wire all the subsequent documentation files together with clear links.

### 2. `docs/01-Architecture-and-Vertical-Slices.md`

- Explain the folder structure (`src/Conduit/Features/`).
- Compare standard Layered Architecture (Controllers, Services, Repositories) vs. Vertical Slice Architecture.
- Explain _why_ this project organizes files by feature (grouping the Controller, Command, and Handler in the same namespace/folder).

### 3. `docs/02-Pipeline-and-Middleware.md`

- Explain the .NET Request Pipeline starting from `Program.cs` / HTTP server startup.
- Explain Middleware (analogous to Servlet Filters/Interceptors).
- Show where routing, error handling (specifically the custom error handling middleware in this repo), and authentication happen.

### 4. `docs/03-Dependency-Injection.md`

- Explain the built-in .NET Core DI container (`AddTransient`, `AddScoped`, `AddSingleton`).
- Show where dependencies are registered (look for `IServiceCollection` extensions) and how they are injected.

### 5. `docs/04-EF-Core-and-LINQ.md`

- Explain Entity Framework Core (analogous to Hibernate) and the `DbContext`.
- Explain how domain entities (like `Article.cs`) are mapped to the SQLite database.
- Show how Handlers use LINQ to query the database, and explain how LINQ translates to SQL under the hood.

### 6. `docs/05-CQRS-and-API-Endpoint-Flows.md`

- Explain the CQRS pattern and the `MediatR` library.
- **Deep Dive Flow 1 (Write Operation):** Trace the "Create Article" endpoint (`src/Conduit/Features/Articles/Create.cs`). Trace the exact flow from the HTTP POST -> Controller -> MediatR Command -> Handler -> EF Core Save.
- **Deep Dive Flow 2 (Read Operation):** Trace the "Get Article" endpoint (`src/Conduit/Features/Articles/Details.cs`). Trace the flow from HTTP GET -> MediatR Query -> Handler -> LINQ query -> Return.

### 7. `docs/06-Validation-and-Mapping.md`

- Explain how **FluentValidation** works in this project. How does it intercept bad requests before they hit the business logic? (Look at the MediatR pipeline behaviors).
- Explain **AutoMapper**. How and why does the project map database Entities (like `User`) to output ViewModels/Envelopes (like `UserEnvelope`)?

### 8. `docs/07-Security-and-JWT.md`

- Explain how Authentication and Authorization are handled.
- Trace how a JWT token is generated during Login and validated on subsequent requests.
- Explain the `ICurrentUserAccessor` (how the application knows _who_ is making the request deep inside the MediatR handlers).

**Output Constraints:**

- Output the exact markdown content for each file.
- Use clean, well-commented C# code blocks.
- Always reference the actual file names and paths as they exist in the `gothinkster/aspnetcore-realworld-example-app` repository.
- Ensure the tone is instructional, moving from basic .NET concepts to advanced implementation details.
