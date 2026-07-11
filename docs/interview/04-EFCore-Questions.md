# Interview Questions: EF Core & LINQ

## Beginner

1. **What is the `ConduitContext` and what is its role?**
   > It is the EF Core `DbContext` — equivalent to Hibernate's `SessionFactory`/`EntityManager`. It manages entity instances, tracks changes, and translates LINQ queries to SQL. It has `DbSet<T>` properties for each entity (e.g., `DbSet<Article> Articles`).

2. **What does `.Include(x => x.Author)` do?**
   > It performs an eager-load (SQL LEFT JOIN) to load the related `Author` (Person) entity along with each Article. Equivalent to Hibernate's `JOIN FETCH`.

## Intermediate

3. **What is `AsNoTracking()` and why is it used throughout this project?**
   > It tells EF Core not to track the returned entities for changes. This improves performance and reduces memory usage because EF Core does not create change-tracking snapshots. It is used on all read-only queries (GET endpoints).

4. **How does LINQ translate to SQL in EF Core?**
   > EF Core builds an expression tree from the LINQ query (e.g., `context.Articles.Where(x => x.Slug == slug).FirstOrDefaultAsync()`). When `.ToListAsync()` or `.FirstOrDefaultAsync()` is called, the expression tree is compiled to SQL (e.g., `SELECT * FROM Articles WHERE Slug = @p0 LIMIT 1`).

## Advanced

5. **What is the difference between `FirstAsync()` and `FirstOrDefaultAsync()`?**
   > `FirstAsync()` throws `InvalidOperationException` if no result is found. `FirstOrDefaultAsync()` returns `null` (default) if not found. `Details.cs` uses `FirstOrDefaultAsync()` with a manual null check and `RestException` for a 404 response.

6. **Why are composite keys configured in `OnModelCreating` instead of using data annotations?**
   > EF Core cannot infer composite keys from conventions. They must be configured via the Fluent API in `OnModelCreating`. Entity Framework Core's Fluent API is more powerful (supports cascade delete behavior, composite keys, etc.) than data annotations and keeps entity classes clean.

7. **Explain the `GetAllData()` extension method pattern. When would you use this vs. ad-hoc `.Include()` calls?**
   > `GetAllData()` is a reusable extension on `DbSet<Article>` that always includes the same related data (Author, Favorites, Tags). It prevents repeating the same `.Include()` chains across multiple handlers. Use this pattern when a set of entities always needs the same related data loaded. For query-specific needs, use ad-hoc `.Include()`.

---

**← [Previous: DI Questions](./03-DI-Questions.md)** • **[Next: CQRS Questions →](./05-CQRS-Questions.md)**
