# Interview Questions: Architecture & Vertical Slices

## Beginner

1. **What is the difference between Layered Architecture and Vertical Slice Architecture?**
   > In layered architecture, code is organized by technical role (controllers in one folder, services in another). In vertical slices, code is organized by business feature — everything for "Create Article" lives together. This project uses vertical slices under `Features/`.

2. **What goes in the `Domain/` folder vs. the `Features/` folder?**
   > `Domain/` holds plain entity classes (like `Article.cs`, `Person.cs`) that map to database tables. `Features/` holds the API logic — controllers, commands, queries, validators, handlers, and response DTOs.

## Intermediate

3. **Why does each feature file (e.g., `Create.cs`) contain multiple classes (Command, Validator, Handler) in one file?**
   > C# allows multiple types per file, and this project groups all the types needed for one operation (the data contract, its validation rules, and its handler) together for cohesion. The classes are small, so this improves discoverability without harming readability.

4. **How would you add a new feature (e.g., "Article Bookmarking") to this project?**
   > Create a new folder `Features/Bookmarks/`, add a `BookmarksController.cs` (with routes), a `Create.cs` (with Command + Validator + Handler), and optionally a `Delete.cs`. Register no new services unless you need a new infrastructure dependency.

## Advanced

5. **What happens when two features need to share common logic? Where does it go?**
   > Shared logic goes into `Infrastructure/` (e.g., the `ICurrentUserAccessor` is shared across `Articles`, `Users`, `Comments`, and `Profiles` features). Alternatively, you can extract a shared service interface + implementation and register it in DI. The key is that the **folder** stays feature-specific, but shared services live in `Infrastructure/`.

6. **How does vertical slicing affect testing compared to layered architecture?**
   > It simplifies testing because each feature is self-contained. You test `Create.Handler` directly without needing to mock a service layer. Integration tests can target a single feature folder. In layered architecture, you often mock multiple layers (controller → service → repository), creating more test infrastructure.

---

**← [Back to Interview Index](./README.md)** • **[Next: Pipeline & Middleware Questions →](./02-Middleware-Questions.md)**
