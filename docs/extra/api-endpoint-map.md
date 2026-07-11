# API Endpoint ↔ Code Cross-Reference

Every RealWorld API endpoint mapped to its exact controller, handler, validator, and SQL.

---

## Users

### `POST /users` — Register

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Users/UsersController.cs:11` — `[Route("users")]` |
| Action | `UsersController.Create()` at line 12 |
| MediatR Command | `src/Conduit/Features/Users/Create.cs:21` — `record Command(UserData User) : IRequest<UserEnvelope>` |
| Validator | `Create.CommandValidator` at line 23 — checks Username, Email, Password not empty |
| Handler | `Create.Handler` at line 33 — checks uniqueness, hashes password, saves Person, generates JWT |
| SQL Generated | `SELECT EXISTS(SELECT 1 FROM Persons WHERE Username = @p0)` → `INSERT INTO Persons (Username, Email, Hash, Salt, ...) VALUES (...)` |

**Response:** `201 { "user": { "email", "token", "username", "bio", "image" } }`

---

### `POST /users/login` — Login

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Users/UsersController.cs:11` |
| Action | `UsersController.Login()` at line 17 |
| MediatR Command | `src/Conduit/Features/Users/Login.cs:25` — `record Command(UserData User) : IRequest<UserEnvelope>` |
| Validator | `Login.CommandValidator` at line 27 — checks Email, Password not empty |
| Handler | `Login.Handler` at line 37 — finds Person by email, verifies hash, generates JWT |
| SQL Generated | `SELECT * FROM Persons WHERE Email = @p0 LIMIT 2` |

---

### `GET /user` — Get Current User (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Users/UserController.cs:11` — `[Route("user")]` |
| Action | `UserController.GetCurrent()` at line 16 |
| Auth | `[Authorize(AuthenticationSchemes = JwtIssuerOptions.Schemes)]` on class |
| MediatR Query | `src/Conduit/Features/Users/Details.cs:17` — `record Query(string Username) : IRequest<UserEnvelope>` |
| Validator | `Details.QueryValidator` at line 19 — checks Username not empty |
| Handler | `Details.QueryHandler` at line 24 — finds Person by username, maps to User DTO |
| SQL Generated | `SELECT * FROM Persons WHERE Username = @p0 LIMIT 2` |

---

### `PUT /user` — Update User (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Users/UserController.cs:11` |
| Action | `UserController.UpdateUser()` at line 22 |
| MediatR Command | `src/Conduit/Features/Users/Edit.cs:31` — `record Command(UserData User) : IRequest<UserEnvelope>` |
| Validator | `Edit.CommandValidator` at line 33 — checks User not null |
| Handler | `Edit.Handler` at line 38 — loads current user via `ICurrentUserAccessor`, updates fields |
| SQL Generated | `SELECT * FROM Persons WHERE Username = @p0 LIMIT 2` → `UPDATE Persons SET Username = @p1, ...` |

---

## Articles

### `GET /articles` — List Articles

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Articles/ArticlesController.cs:13` — `[Route("articles")]` |
| Action | `ArticlesController.Get()` at line 14 |
| MediatR Query | `src/Conduit/Features/Articles/List.cs:15` — `record Query(Tag, Author, FavoritedUsername, Limit, Offset, IsFeed)` |
| Handler | `List.QueryHandler` at line 20 — builds filtered query, paginates |
| SQL Generated | `SELECT a.*, p.*, af.*, at.* FROM Articles a LEFT JOIN Persons p ON ... WHERE ... ORDER BY a.CreatedAt DESC LIMIT @p0 OFFSET @p1` |

---

### `POST /articles` — Create Article (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Articles/ArticlesController.cs:13` |
| Action | `ArticlesController.Create()` at line 31 |
| Auth | `[Authorize(AuthenticationSchemes = JwtIssuerOptions.Schemes)]` |
| MediatR Command | `src/Conduit/Features/Articles/Create.cs:17` — `record Command(ArticleData Article)` |
| Validator | `Create.ArticleDataValidator` at line 13 — Title, Description, Body not empty |
| Handler | `Create.Handler` at line 35 — resolves author from JWT, creates tags, creates Article, saves |
| SQL Generated | `SELECT * FROM Persons WHERE Username = @p0` → `SELECT * FROM Tags WHERE TagId = @p0` → `INSERT INTO Articles (...)` → `INSERT INTO ArticleTags (ArticleId, TagId)` |

---

### `GET /articles/{slug}` — Get Article

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Articles/ArticlesController.cs:13` |
| Action | `ArticlesController.Get(string slug)` at line 27 |
| MediatR Query | `src/Conduit/Features/Articles/Details.cs:10` — `record Query(string Slug)` |
| Validator | `Details.QueryValidator` at line 12 — Slug not empty |
| Handler | `Details.QueryHandler` at line 16 — loads article with all includes, throws 404 if missing |
| SQL Generated | `SELECT a.*, p.*, af.*, at.* FROM Articles a LEFT JOIN Persons p ON ... WHERE a.Slug = @p0 LIMIT 2` |

---

### `PUT /articles/{slug}` — Update Article (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Articles/ArticlesController.cs:13` |
| Action | `ArticlesController.Edit()` at line 36 |
| MediatR Command | `src/Conduit/Features/Articles/Edit.cs:18` — `record Command(Model Model, string Slug)` |
| Validator | `Edit.CommandValidator` at line 22 — Model.Article not null |
| Handler | `Edit.Handler` at line 26 — loads article, updates fields, syncs tags |
| SQL Generated | `SELECT * FROM Articles WHERE Slug = @p0 LIMIT 2` → `UPDATE Articles SET ...` → `INSERT/DELETE ArticleTags` |

---

### `DELETE /articles/{slug}` — Delete Article (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Articles/ArticlesController.cs:13` |
| Action | `ArticlesController.Delete()` at line 41 |
| MediatR Command | `src/Conduit/Features/Articles/Delete.cs:10` — `record Command(string Slug)` |
| Validator | `Delete.CommandValidator` at line 12 — Slug not empty |
| Handler | `Delete.QueryHandler` at line 18 — deletes article by slug |
| SQL Generated | `SELECT * FROM Articles WHERE Slug = @p0 LIMIT 2` → `DELETE FROM Articles WHERE ArticleId = @p0` |

---

### `GET /articles/feed` — Get Feed (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Articles/ArticlesController.cs:19` |
| Action | `ArticlesController.GetFeed()` at line 20 |
| MediatR | Same `List.Query` with `IsFeed = true` |
| Handler | `List.QueryHandler` — filters to articles by followed authors |
| SQL Generated | `SELECT * FROM Articles WHERE AuthorId IN (SELECT TargetId FROM FollowedPeople WHERE ObserverId = @p0) ORDER BY CreatedAt DESC` |

---

## Comments

### `POST /articles/{slug}/comments` — Create Comment (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Comments/CommentsController.cs:13` — `[Route("articles")]` |
| Action | `CommentsController.Create()` at line 16 |
| MediatR Command | `src/Conduit/Features/Comments/Create.cs:16` — `record Command(Model Model, string Slug)` |
| Validator | `Create.CommandValidator` at line 19 — Comment.Body not empty |
| Handler | `Create.Handler` at line 23 — loads article, creates comment, adds to article |
| SQL Generated | `SELECT * FROM Articles WHERE Slug = @p0 LIMIT 2` → `INSERT INTO Comments (Body, AuthorId, ArticleId, ...) VALUES (...)` |

---

### `GET /articles/{slug}/comments` — Get Comments

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Comments/CommentsController.cs:13` |
| Action | `CommentsController.Get()` at line 23 |
| MediatR Query | `src/Conduit/Features/Comments/List.cs:10` — `record Query(string Slug)` |
| Handler | `List.QueryHandler` at line 14 — loads article with comments and authors |
| SQL Generated | `SELECT * FROM Articles WHERE Slug = @p0 LIMIT 2` → `SELECT c.*, p.* FROM Comments c LEFT JOIN Persons p ON c.AuthorId = p.PersonId WHERE c.ArticleId = @p0` |

---

### `DELETE /articles/{slug}/comments/{id}` — Delete Comment (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Comments/CommentsController.cs:13` |
| Action | `CommentsController.Delete()` at line 28 |
| MediatR Command | `src/Conduit/Features/Comments/Delete.cs:10` — `record Command(string Slug, int Id)` |
| Handler | `Delete.QueryHandler` at line 18 — loads article with comments, removes matching comment |
| SQL Generated | `SELECT * FROM Articles WHERE Slug = @p0 LIMIT 2` → `DELETE FROM Comments WHERE CommentId = @p0` |

---

## Favorites

### `POST /articles/{slug}/favorite` — Favorite Article (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Favorites/FavoritesController.cs:13` — `[Route("articles")]` |
| Action | `FavoritesController.FavoriteAdd()` at line 16 |
| MediatR Command | `src/Conduit/Features/Favorites/Add.cs:10` — `record Command(string Slug)` |
| Validator | `Add.CommandValidator` at line 12 — Slug not empty |
| Handler | `Add.QueryHandler` at line 18 — finds article + person, creates ArticleFavorite if not exists |
| SQL Generated | `SELECT * FROM Articles WHERE Slug = @p0` → `SELECT * FROM ArticleFavorites WHERE ArticleId = @p0 AND PersonId = @p1` → `INSERT INTO ArticleFavorites (...)` |

---

### `DELETE /articles/{slug}/favorite` — Unfavorite Article (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Favorites/FavoritesController.cs:13` |
| Action | `FavoritesController.FavoriteDelete()` at line 20 |
| MediatR Command | `src/Conduit/Features/Favorites/Delete.cs:10` — `record Command(string Slug)` |
| Handler | `Delete.QueryHandler` at line 17 — removes ArticleFavorite if exists |
| SQL Generated | `SELECT * FROM ArticleFavorites WHERE ArticleId = @p0 AND PersonId = @p1` → `DELETE FROM ArticleFavorites WHERE ArticleId = @p0 AND PersonId = @p1` |

---

## Profiles & Followers

### `GET /profiles/{username}` — Get Profile

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Profiles/ProfilesController.cs:9` — `[Route("profiles")]` |
| Action | `ProfilesController.Get()` at line 10 |
| MediatR Query | `src/Conduit/Features/Profiles/Details.cs:10` — `record Query(string Username)` |
| Handler | `Details.QueryHandler` → delegates to `ProfileReader.ReadProfile()` |
| Business Logic | `src/Conduit/Features/Profiles/ProfileReader.cs:18` — loads person, checks if current user follows them |
| SQL Generated | `SELECT * FROM Persons WHERE Username = @p0` → `SELECT * FROM FollowedPeople WHERE ObserverId = @p0 AND TargetId = @p1` |

---

### `POST /profiles/{username}/follow` — Follow User (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Followers/FollowersController.cs:13` — `[Route("profiles")]` |
| Action | `FollowersController.Follow()` at line 16 |
| MediatR Command | `src/Conduit/Features/Followers/Add.cs:10` — `record Command(string Username)` |
| Handler | `Add.QueryHandler` at line 19 — creates FollowedPeople record |
| SQL Generated | `INSERT INTO FollowedPeople (ObserverId, TargetId) VALUES (@p0, @p1)` |

---

### `DELETE /profiles/{username}/follow` — Unfollow User (Authenticated)

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Followers/FollowersController.cs:13` |
| Action | `FollowersController.Unfollow()` at line 20 |
| MediatR Command | `src/Conduit/Features/Followers/Delete.cs:10` — `record Command(string Username)` |
| Handler | `Delete.QueryHandler` at line 18 — removes FollowedPeople record |
| SQL Generated | `DELETE FROM FollowedPeople WHERE ObserverId = @p0 AND TargetId = @p1` |

---

## Tags

### `GET /tags` — Get Tags

| Aspect | Location |
|--------|----------|
| Route | `src/Conduit/Features/Tags/TagsController.cs:9` — `[Route("tags")]` |
| Action | `TagsController.Get()` at line 10 |
| MediatR Query | `src/Conduit/Features/Tags/List.cs:13` — `record Query : IRequest<TagsEnvelope>` |
| Handler | `List.QueryHandler` at line 15 — orders by TagId |
| SQL Generated | `SELECT t."TagId" FROM "Tags" AS t ORDER BY t."TagId"` |

---

## Map Summary

| Method | Path | Auth? | Controller File | Handler File |
|--------|------|-------|----------------|--------------|
| POST | /users | No | `Users/UsersController.cs` | `Users/Create.cs` |
| POST | /users/login | No | `Users/UsersController.cs` | `Users/Login.cs` |
| GET | /user | Yes | `Users/UserController.cs` | `Users/Details.cs` |
| PUT | /user | Yes | `Users/UserController.cs` | `Users/Edit.cs` |
| GET | /articles | No | `Articles/ArticlesController.cs` | `Articles/List.cs` |
| GET | /articles/feed | Yes | `Articles/ArticlesController.cs` | `Articles/List.cs` |
| POST | /articles | Yes | `Articles/ArticlesController.cs` | `Articles/Create.cs` |
| GET | /articles/:slug | No | `Articles/ArticlesController.cs` | `Articles/Details.cs` |
| PUT | /articles/:slug | Yes | `Articles/ArticlesController.cs` | `Articles/Edit.cs` |
| DELETE | /articles/:slug | Yes | `Articles/ArticlesController.cs` | `Articles/Delete.cs` |
| POST | /articles/:slug/comments | Yes | `Comments/CommentsController.cs` | `Comments/Create.cs` |
| GET | /articles/:slug/comments | No | `Comments/CommentsController.cs` | `Comments/List.cs` |
| DELETE | /articles/:slug/comments/:id | Yes | `Comments/CommentsController.cs` | `Comments/Delete.cs` |
| POST | /articles/:slug/favorite | Yes | `Favorites/FavoritesController.cs` | `Favorites/Add.cs` |
| DELETE | /articles/:slug/favorite | Yes | `Favorites/FavoritesController.cs` | `Favorites/Delete.cs` |
| GET | /profiles/:username | No | `Profiles/ProfilesController.cs` | `Profiles/Details.cs` |
| POST | /profiles/:username/follow | Yes | `Followers/FollowersController.cs` | `Followers/Add.cs` |
| DELETE | /profiles/:username/follow | Yes | `Followers/FollowersController.cs` | `Followers/Delete.cs` |
| GET | /tags | No | `Tags/TagsController.cs` | `Tags/List.cs` |

---

**← [Previous: Trace a Request Live](./trace-a-request-live.md)** • **[Next: Java ↔ .NET Cheatsheet →](./java-dotnet-cheatsheet.md)**
