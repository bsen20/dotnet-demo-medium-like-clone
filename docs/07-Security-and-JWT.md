# Security and JWT

## Authentication Flow Overview

```mermaid
flowchart TD
    subgraph "Phase 1: Registration"
        REG["POST /users
        { username, email, password }"] --> REG_H["Registration Handler"]
        REG_H --> HASH["Hash password + random salt"]
        REG_H --> SAVE_DB["Save Person to DB
        (with Hash + Salt)"]
        SAVE_DB --> GEN_JWT["JwtTokenGenerator
        .CreateToken(username)"]
        GEN_JWT --> RESP1["Response:
        { user: { token, email, ... } }"]
    end

    subgraph "Phase 2: Login"
        LOGIN["POST /users/login
        { email, password }"] --> LOGIN_H["Login Handler"]
        LOGIN_H --> FIND["Find Person by email"]
        FIND --> |"Not found"| ERR401["401 Unauthorized"]
        FIND --> |"Found"| COMP["Hash(input + stored salt)"]
        COMP --> |"Hashes don't match"| ERR401
        COMP --> |"Hashes match"| GEN_JWT2["Generate JWT
        (sub = username)"]
        GEN_JWT2 --> RESP2["Response:
        { user: { token, ... } }"]
    end

    subgraph "Phase 3: Authenticated Request"
        AUTH_REQ["POST /articles
        Authorization: Token &lt;jwt&gt;"] --> JWT_MW["JwtBearerMiddleware"]
        JWT_MW --> EVT["OnMessageReceived:
        strip 'Token ' prefix"]
        EVT --> VALIDATE["Validate:
        - signature
        - issuer
        - audience
        - expiration"]
        VALIDATE --> |"Invalid"| 401["401 Unauthorized"]
        VALIDATE --> |"Valid"| PRINC["Create ClaimsPrincipal
        Set HttpContext.User"]
        PRINC --> AUTHORIZE["[Authorize] attribute
        checks User.Identity.IsAuthenticated"]
        AUTHORIZE --> ACCESSOR["Handler calls
        currentUserAccessor
        .GetCurrentUsername()
        ← reads sub claim"]
        ACCESSOR --> HANDLER["Handler knows
        who is making the request"]
    end

    style ERR401 fill:#ffebee,stroke:#f44336
    style GEN_JWT fill:#e8f5e9,stroke:#4caf50
    style GEN_JWT2 fill:#e8f5e9,stroke:#4caf50
    style ACCESSOR fill:#e3f2fd,stroke:#1976d2
```

---

## Part 1: Password Hashing (Registration)

### IPasswordHasher / PasswordHasher

```csharp
// src/Conduit/Infrastructure/Security/IPasswordHasher.cs
public interface IPasswordHasher : IDisposable
{
    public Task<byte[]> Hash(string password, byte[] salt);
}

// src/Conduit/Infrastructure/Security/PasswordHasher.cs
public class PasswordHasher : IPasswordHasher
{
    private readonly HMACSHA512 x = new(Encoding.UTF8.GetBytes("realworld"));

    public Task<byte[]> Hash(string password, byte[] salt)
    {
        var bytes = Encoding.UTF8.GetBytes(password);
        var allBytes = new byte[bytes.Length + salt.Length];
        Buffer.BlockCopy(bytes, 0, allBytes, 0, bytes.Length);
        Buffer.BlockCopy(salt, 0, allBytes, bytes.Length, salt.Length);
        return x.ComputeHashAsync(new MemoryStream(allBytes));
    }
}
```

**How it works:**

```mermaid
flowchart LR
    subgraph "Password Hashing"
        PW["Plain-text password"] --> COMBINE["Combine password + salt"]
        SALT["Random salt (GUID bytes)"] --> COMBINE
        COMBINE --> HMAC["HMACSHA512
        .ComputeHashAsync()"]
        HMAC --> STORE["Store Hash + Salt
        on Person entity"]
    end

    subgraph "Password Verification (Login)"
        PW2["Input password"] --> COMBINE2["Combine password + stored salt"]
        SALT2["Stored salt"] --> COMBINE2
        COMBINE2 --> HMAC2["HMACSHA512
        .ComputeHashAsync()"]
        HMAC2 --> COMPARE{"SequenceEqual
        with stored Hash?"}
        STORED_HASH["Stored Hash"] --> COMPARE
        COMPARE -->|"Yes"| OK["✅ Authenticated"]
        COMPARE -->|"No"| FAIL["❌ Unauthorized"]
    end

    style OK fill:#e8f5e9,stroke:#4caf50
    style FAIL fill:#ffebee,stroke:#f44336
```

### Registration Handler

```csharp
// src/Conduit/Features/Users/Create.cs
public class Handler(...) : IRequestHandler<Command, UserEnvelope>
{
    public async Task<UserEnvelope> Handle(Command message, CancellationToken cancellationToken)
    {
        // 1. Check uniqueness
        if (await context.Persons.AnyAsync(x => x.Username == message.User.Username, ct))
            throw new RestException(HttpStatusCode.BadRequest, new { Username = Constants.IN_USE });

        // 2. Hash password
        var salt = Guid.NewGuid().ToByteArray();
        var person = new Person
        {
            Username = message.User.Username,
            Email = message.User.Email,
            Hash = await passwordHasher.Hash(message.User.Password!, salt),
            Salt = salt,
        };

        // 3. Persist
        await context.Persons.AddAsync(person, ct);
        await context.SaveChangesAsync(ct);

        // 4. Map + generate token
        var user = mapper.Map<Person, User>(person);
        user.Token = jwtTokenGenerator.CreateToken(person.Username!);
        return new UserEnvelope(user);
    }
}
```

---

## Part 2: Login / JWT Generation

### Login Handler

```csharp
// src/Conduit/Features/Users/Login.cs
public class Handler(...) : IRequestHandler<Command, UserEnvelope>
{
    public async Task<UserEnvelope> Handle(Command message, CancellationToken cancellationToken)
    {
        var person = await context.Persons
            .Where(x => x.Email == message.User.Email)
            .SingleOrDefaultAsync(cancellationToken);

        if (person == null)
            throw new RestException(HttpStatusCode.Unauthorized, new { Error = "Invalid email / password." });

        var hash = await passwordHasher.Hash(message.User.Password!, person.Salt);
        if (!person.Hash.SequenceEqual(hash))
            throw new RestException(HttpStatusCode.Unauthorized, new { Error = "Invalid email / password." });

        var user = mapper.Map<Domain.Person, User>(person);
        user.Token = jwtTokenGenerator.CreateToken(person.Username!);  // ← JWT generated here
        return new UserEnvelope(user);
    }
}
```

### JwtTokenGenerator

```csharp
// src/Conduit/Infrastructure/Security/JwtTokenGenerator.cs
public class JwtTokenGenerator(IOptions<JwtIssuerOptions> jwtOptions) : IJwtTokenGenerator
{
    public string CreateToken(string username)
    {
        var claims = new[]
        {
            new Claim(JwtRegisteredClaimNames.Sub, username),        // "sub" = subject = username
            new Claim(JwtRegisteredClaimNames.Jti, _jwtOptions.JtiGenerator()),  // unique token ID
            new Claim(JwtRegisteredClaimNames.Iat,
                new DateTimeOffset(_jwtOptions.IssuedAt).ToUnixTimeSeconds().ToString(),
                ClaimValueTypes.Integer64),                         // issued at time
        };

        var jwt = new JwtSecurityToken(
            _jwtOptions.Issuer,
            _jwtOptions.Audience,
            claims,
            _jwtOptions.NotBefore,     // now
            _jwtOptions.Expiration,    // now + 5 minutes
            _jwtOptions.SigningCredentials
        );

        return new JwtSecurityTokenHandler().WriteToken(jwt);
    }
}
```

### JWT Token Structure

```mermaid
flowchart LR
    subgraph "JWT Structure"
        direction TB
        HEADER["HEADER
        {
          'alg': 'HS256',
          'typ': 'JWT'
        }"]
        PAYLOAD["PAYLOAD
        {
          'sub': 'username',      ← claims
          'jti': 'guid',
          'iat': timestamp,
          'iss': 'issuer',
          'aud': 'audience',
          'exp': expiration,
          'nbf': notBefore
        }"]
        SIGN["SIGNATURE
        HMACSHA256(
          base64UrlEncode(header) + '.' +
          base64UrlEncode(payload),
          secretKey
        )"]
    end

    HEADER --> TOKEN
    PAYLOAD --> TOKEN
    SIGN --> TOKEN

    TOKEN["eyJhbGciOiJI...
    (Base64-encoded JWT string)"]

    style HEADER fill:#fff3e0,stroke:#ff9800
    style PAYLOAD fill:#e3f2fd,stroke:#1976d2
    style SIGN fill:#e8f5e9,stroke:#4caf50
```

### JwtIssuerOptions

```csharp
// src/Conduit/Infrastructure/Security/JwtIssuerOptions.cs
public class JwtIssuerOptions
{
    public const string Schemes = "Bearer";
    public string? Issuer { get; set; }
    public string? Audience { get; set; }
    public DateTime NotBefore => DateTime.UtcNow;
    public DateTime IssuedAt => DateTime.UtcNow;
    public TimeSpan ValidFor { get; set; } = TimeSpan.FromMinutes(5);
    public DateTime Expiration => IssuedAt.Add(ValidFor);
    public Func<string> JtiGenerator => () => Guid.NewGuid().ToString();
    public SigningCredentials? SigningCredentials { get; set; }
}
```

---

## Part 3: JWT Validation (On Every Authenticated Request)

### JWT Configuration in ServicesExtensions

```csharp
// src/Conduit/ServicesExtensions.cs

public static void AddJwt(this IServiceCollection services)
{
    var signingKey = new SymmetricSecurityKey(
        "somethinglongerforthisdumbalgorithmisrequired"u8.ToArray()
    );
    var signingCredentials = new SigningCredentials(signingKey, SecurityAlgorithms.HmacSha256);

    services.Configure<JwtIssuerOptions>(options =>
    {
        options.Issuer = "issuer";
        options.Audience = "audience";
        options.SigningCredentials = signingCredentials;
    });

    var tokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuerSigningKey = true,
        IssuerSigningKey = signingCredentials.Key,
        ValidateIssuer = true,
        ValidIssuer = "issuer",
        ValidateAudience = true,
        ValidAudience = "audience",
        ValidateLifetime = true,
        ClockSkew = TimeSpan.Zero,
    };

    services
        .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
        .AddJwtBearer(options =>
        {
            options.TokenValidationParameters = tokenValidationParameters;
            options.Events = new JwtBearerEvents
            {
                OnMessageReceived = (context) =>
                {
                    var token = context.HttpContext.Request.Headers.Authorization.ToString();
                    if (token.StartsWith("Token ", StringComparison.OrdinalIgnoreCase))
                    {
                        context.Token = token["Token ".Length..].Trim();
                    }
                    return Task.CompletedTask;
                },
            };
        });
}
```

**Key details:**

- **`OnMessageReceived` event:** The RealWorld spec uses `Authorization: Token <jwt>` (not `Bearer <jwt>`). This event intercepts the header, strips the `Token ` prefix, and sets `context.Token` so the JWT middleware can validate it. The scheme name is still `"Bearer"`.

- **`TokenValidationParameters`:**
  - `ValidateIssuerSigningKey = true` — verifies the token was signed with our key.
  - `ValidateLifetime = true` — rejects expired tokens.
  - `ClockSkew = TimeSpan.Zero` — no grace period for expiration.

- **`SymmetricSecurityKey`:** In production, this key would come from a secure store (Azure Key Vault, environment variable, etc.), not hardcoded.

---

## Part 4: ICurrentUserAccessor — Who Is Making This Request?

### The Interface

```csharp
// src/Conduit/Infrastructure/ICurrentUserAccessor.cs
public interface ICurrentUserAccessor
{
    public string? GetCurrentUsername();
}
```

### The Implementation

```csharp
// src/Conduit/Infrastructure/CurrentUserAccessor.cs
public class CurrentUserAccessor(IHttpContextAccessor httpContextAccessor) : ICurrentUserAccessor
{
    public string? GetCurrentUsername() =>
        httpContextAccessor
            .HttpContext?.User.Claims
            .FirstOrDefault(x => x.Type == ClaimTypes.NameIdentifier)
            ?.Value;
}
```

**How it works step by step:**

```mermaid
flowchart LR
    subgraph "JWT Validation (Middleware)"
        DIR1["HttpContext.User
        = ClaimsPrincipal
        (set by JWT middleware)"] --> CLAIM["sub claim
        = username"]
    end

    subgraph "CurrentUserAccessor"
        CUA["CurrentUserAccessor
        (implements ICurrentUserAccessor)"] --> GET["GetCurrentUsername()"]
        GET --> ACCESS["access HttpContext
        via IHttpContextAccessor"]
        ACCESS --> READ["Read ClaimTypes
        .NameIdentifier
        (= sub claim)"]
        READ --> RETURN["return username (string)"]
    end

    subgraph "Handler (e.g., Create.cs)"
        HDL["Handler receives
        ICurrentUserAccessor
        via constructor"] --> CALL["currentUserAccessor
        .GetCurrentUsername()"]
        CALL --> USE["Use username to
        find author in DB"]
    end

    CLAIM --> GET
    RETURN --> CALL
```

1. The JWT middleware validates the token and creates a `ClaimsPrincipal` (stored as `HttpContext.User`).
2. The token had a `sub` claim containing the username (set in `CreateToken`).
3. `CurrentUserAccessor` accesses the current `HttpContext` via `IHttpContextAccessor`, reads the `ClaimTypes.NameIdentifier` claim (`sub`), and returns the username.
4. This is injected into any handler that needs it.

**Why not just use `HttpContext.User` directly in handlers?**
- Handlers should not depend on `HttpContext` (an infrastructure concern) — they work with application-level abstractions (`ICurrentUserAccessor`).
- This makes handlers testable without setting up an HTTP context.

### Usage in Handlers

```csharp
// src/Conduit/Features/Articles/Create.cs
var author = await context.Persons.FirstAsync(
    x => x.Username == currentUserAccessor.GetCurrentUsername(),
    cancellationToken
);
```

```csharp
// src/Conduit/Features/Users/Edit.cs
var currentUsername = currentUserAccessor.GetCurrentUsername();
var person = await context.Persons.Where(x => x.Username == currentUsername)
    .FirstOrDefaultAsync(cancellationToken);
```

---

## Part 5: [Authorize] Attribute

Controllers and actions are protected with the `[Authorize]` attribute:

```csharp
// src/Conduit/Features/Articles/ArticlesController.cs
[HttpPost]
[Authorize(AuthenticationSchemes = JwtIssuerOptions.Schemes)]
public Task<ArticleEnvelope> Create(...) => ...

// src/Conduit/Features/Users/UserController.cs (full class is protected)
[Route("user")]
[Authorize(AuthenticationSchemes = JwtIssuerOptions.Schemes)]
public class UserController(IMediator mediator, ICurrentUserAccessor currentUserAccessor)
```

`AuthenticationSchemes = JwtIssuerOptions.Schemes` (which equals `"Bearer"`) tells ASP.NET Core to use JWT Bearer authentication for this endpoint.

Public endpoints (like `GET /articles`, `POST /users`, `POST /users/login`) **do not** have `[Authorize]` — they are accessible without a token.

---

## Token Lifecycle Diagram

```mermaid
sequenceDiagram
    participant Client as HTTP Client
    participant Server as Web API
    participant DB as SQLite Database

    Note over Client,DB: === REGISTRATION ===
    Client->>+Server: POST /users { username, email, password }
    Server->>DB: Check Username/Email uniqueness
    Server->>Server: Hash password + random salt (HMACSHA512)
    Server->>DB: INSERT Person (Hash, Salt, ...)
    Server->>Server: JwtTokenGenerator.CreateToken(username)
    Server-->>-Client: { user: { token: "eyJ...", email, username } }
    Note over Client: Client stores token in localStorage

    Note over Client,DB: === LOGIN ===
    Client->>+Server: POST /users/login { email, password }
    Server->>DB: SELECT Person WHERE Email = ?
    Server->>Server: Hash(input + stored salt)
    Server->>Server: Compare Hashes
    Server->>Server: JwtTokenGenerator.CreateToken(username)
    Server-->>-Client: { user: { token: "eyJ...", email, username } }

    Note over Client,DB: === AUTHENTICATED REQUEST ===
    Client->>+Server: POST /articles
    Note over Client: Authorization: Token eyJ...
    Server->>Server: JwtBearerMiddleware
    Server->>Server: OnMessageReceived: strip "Token " prefix
    Server->>Server: Validate: signature + issuer + audience + expiration
    Server->>Server: Create ClaimsPrincipal (sub = username)
    Server->>Server: [Authorize] → User.Identity.IsAuthenticated
    Server->>Server: Handler → currentUserAccessor.GetCurrentUsername()
    Server->>DB: Query by username from JWT
    DB-->>Server: Author found
    Server-->>-Client: 201 Created
```

---

## Spring/Hibernate Analogy

| Spring Concept                        | .NET Equivalent in This Project            |
| ------------------------------------- | ------------------------------------------ |
| `BCryptPasswordEncoder`              | `IPasswordHasher` + `PasswordHasher`       |
| `JJWT` / `io.jsonwebtoken`           | `System.IdentityModel.Tokens.Jwt`          |
| `SecurityContextHolder.getContext()` | `ICurrentUserAccessor.GetCurrentUsername()` |
| `@PreAuthorize("isAuthenticated()")` | `[Authorize]`                              |
| `UsernamePasswordAuthenticationToken` | JWT `ClaimsPrincipal`                      |
| `.antMatcher("/api/**").permitAll()` | No `[Authorize]` on public endpoints       |
| `JwtTokenProvider` (custom)          | `JwtTokenGenerator`                        |

---

**← [Previous: Validation and Mapping](./06-Validation-and-Mapping.md)** • **[Back to README →](./README.md)**
