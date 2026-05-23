# JWT Module

Sign and verify HS256 JSON Web Tokens. Includes a route guard that validates Bearer tokens automatically.

## When to use

Use `JwtModule` whenever you need stateless authentication:

- Login endpoints that issue tokens
- Protected routes that require a valid token
- Microservices that need to propagate identity across requests

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `JWT_SECRET` | `nexgou-secret` | HMAC-SHA256 signing key |
| `JWT_EXPIRATION` | `24h` | Token TTL (Go duration string: `1h`, `30m`, `7d`) |
| `JWT_ISSUER` | `nexgou` | Value of the `iss` claim |

## API Reference

### `JwtService`

| Method | Signature | Description |
|--------|-----------|-------------|
| `Sign` | `(data map[string]any) (string, error)` | Creates a signed JWT with the configured TTL |
| `SignWithTTL` | `(data map[string]any, ttl time.Duration) (string, error)` | Creates a signed JWT with a custom expiration |
| `Verify` | `(tokenStr string) (*JwtClaims, error)` | Parses and validates a compact JWT string |

### `JwtGuard`

Attach to any route to require a valid Bearer token:

```go
nexgou.Get("/profile", c.Profile).Guard(&nexgou.JwtGuard{Jwt: jwtSvc})
```

### `JwtClaims`

```go
type JwtClaims struct {
    RegisteredClaims  // Issuer, IssuedAt, ExpiresAt, ...
    Data map[string]any
}
```

### Helper

```go
nexgou.ExtractBearerToken(authHeader string) string
```

Extracts the token string from an `Authorization: Bearer <token>` header.

## Practical Usage

### 1. Issue a token on login

```go
func (c *AuthController) Login(ctx *nexgou.Context) error {
    var dto LoginDTO
    ctx.Body(&dto)

    user, err := c.users.FindByEmail(dto.Email)
    if err != nil || !checkPassword(dto.Password, user.PasswordHash) {
        return nexgou.UnauthorizedException("invalid credentials")
    }

    token, err := c.jwt.Sign(map[string]any{
        "sub":   user.ID,
        "email": user.Email,
        "role":  user.Role,
    })
    if err != nil {
        return nexgou.InternalServerErrorException("token generation failed")
    }

    return ctx.JSON(200, nexgou.H{"token": token})
}
```

### 2. Protect a route with JwtGuard

```go
func (c *UserController) Routes() []nexgou.Route {
    return []nexgou.Route{
        nexgou.Get("/me", c.GetProfile).Guard(&nexgou.JwtGuard{Jwt: c.jwt}),
        nexgou.Put("/me", c.UpdateProfile).Guard(&nexgou.JwtGuard{Jwt: c.jwt}),
    }
}
```

### 3. Read claims inside a handler

```go
func (c *UserController) GetProfile(ctx *nexgou.Context) error {
    tokenStr := nexgou.ExtractBearerToken(ctx.Header("Authorization"))
    claims, _ := c.jwt.Verify(tokenStr)

    userID := claims.Data["sub"].(string)
    user, _ := c.users.FindByID(userID)
    return ctx.JSON(200, user)
}
```

### 4. Module wiring

```go
var AppModule = nexgou.Module(nexgou.ModuleOptions{
    Imports: []nexgou.IModule{
        nexgou.ConfigModule,
        nexgou.LogModule,
        nexgou.JwtModule,
    },
    Controllers: []any{NewAuthController, NewUserController},
    Providers:   []any{NewUserService},
})
```

---

# Módulo JWT

Firma y verificación de JSON Web Tokens con HS256. Incluye un guard reutilizable para proteger rutas.

## Cuándo usarlo

Usa `JwtModule` cuando necesites:

- Autenticación stateless mediante tokens en cabeceras `Authorization`
- Firmar claims personalizados (roles, permisos, IDs de usuario)
- Expiración automática de sesiones con `exp`
- Proteger rutas con un guard sin repetir lógica de validación

## Configuración

| Variable | Por defecto | Descripción |
|----------|-------------|-------------|
| `JWT_SECRET` | *(requerido)* | Clave secreta para HMAC-SHA256 |
| `JWT_EXPIRATION` | `24h` | Duración del token (Go duration string) |
| `JWT_ISSUER` | `` | Campo `iss` incluido en el token |

## Referencia de API

### `JwtService`

| Método | Firma | Descripción |
|--------|-------|-------------|
| `Sign` | `(claims map[string]any) (string, error)` | Genera un token con los claims dados |
| `SignWithTTL` | `(claims map[string]any, ttl time.Duration) (string, error)` | Genera un token con TTL explícito |
| `Verify` | `(token string) (map[string]any, error)` | Valida y decodifica un token |

### `JwtGuard`

Middleware que rechaza peticiones sin un token válido en la cabecera `Authorization: Bearer <token>`.

```go
router.Use(nexgou.JwtGuard)
```

Los claims verificados quedan disponibles en el contexto del handler como `ctx.Locals("claims")`.

## Uso práctico

### 1. Generar un token al iniciar sesión

```go
func (c *AuthController) Login(ctx *nexgou.Context) {
    var body LoginDTO
    ctx.Body(&body)

    user, err := c.auth.ValidateUser(body.Email, body.Password)
    if err != nil {
        ctx.JSON(401, map[string]string{"error": "credenciales inválidas"})
        return
    }

    token, err := c.jwt.Sign(map[string]any{
        "sub":   user.ID,
        "email": user.Email,
        "role":  user.Role,
    })
    if err != nil {
        ctx.JSON(500, map[string]string{"error": "error al generar token"})
        return
    }

    ctx.JSON(200, map[string]string{"token": token})
}
```

### 2. Token con TTL personalizado

```go
// Token de corta duración para restablecer contraseña
token, err := c.jwt.SignWithTTL(map[string]any{
    "sub":    user.ID,
    "action": "reset-password",
}, 15*time.Minute)
```

### 3. Verificar un token manualmente

```go
claims, err := c.jwt.Verify(tokenString)
if err != nil {
    return errors.New("token inválido o expirado")
}
userID := claims["sub"].(string)
```

### 4. Proteger rutas con JwtGuard

```go
func (c *UserController) Register(router nexgou.Router) {
    router.POST("/auth/login", c.Login)

    // Estas rutas requieren JWT válido
    router.Use(nexgou.JwtGuard)
    router.GET("/me", c.Profile)
    router.PUT("/me", c.UpdateProfile)
}
```

### 5. Configuración de módulo

```go
var AppModule = nexgou.Module(nexgou.ModuleOptions{
    Imports: []nexgou.IModule{
        nexgou.ConfigModule,
        nexgou.LogModule,
        nexgou.JwtModule,
    },
    Providers: []any{NewAuthController},
})
```
