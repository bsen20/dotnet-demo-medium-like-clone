# Interview Questions: Security & JWT

## Beginner

1. **How does the user prove their identity in this application?**
   > By including a JWT in the `Authorization` header: `Authorization: Token <jwt>`. The JWT is obtained by calling `POST /users/login` or `POST /users`.

2. **What claims are stored in the JWT?**
   > The JWT contains three claims: `sub` (username), `jti` (unique token ID, a GUID), and `iat` (issued-at timestamp).

## Intermediate

3. **How does `CurrentUserAccessor` know who is making the request?**
   > After JWT validation, ASP.NET Core creates a `ClaimsPrincipal` from the token and sets it on `HttpContext.User`. `CurrentUserAccessor` uses `IHttpContextAccessor` to access `HttpContext`, extracts the `ClaimTypes.NameIdentifier` (the `sub` claim), and returns the username.

4. **Why is the `OnMessageReceived` event needed in the JWT configuration?**
   > The RealWorld spec requires `Authorization: Token <jwt>` (with "Token", not "Bearer"). The standard JWT middleware expects `Bearer <jwt>`. The `OnMessageReceived` event translates the custom scheme by stripping "Token " prefix and setting `context.Token`.

## Advanced

5. **How would you implement token refresh?**
   > Add a `POST /users/refresh` endpoint. The login handler would return both an access token (short-lived, 5 min) and a refresh token (long-lived, stored in DB). The refresh endpoint validates the refresh token from the DB, generates a new access token, and optionally rotates the refresh token.

6. **What is the security implication of using a hardcoded signing key (`"somethinglongerforthisdumbalgorithmisrequired"`)?**
   > Anyone with access to the source code can forge valid JWTs. In production, the signing key must be stored securely — environment variables, Azure Key Vault, or a secrets manager. Never commit secrets to source control.

7. **How does this project handle password storage securely?**
   > It uses HMACSHA512 with a per-user random salt (GUID bytes). The salt is stored alongside the hash in the `Person` entity. While this is better than plain text, a proper password hashing algorithm (bcrypt, PBKDF2, Argon2) would be more secure in production.

---

**← [Previous: Validation & Mapping Questions](./06-Validation-Mapping-Questions.md)** • **[Back to Interview Index →](./README.md)**
