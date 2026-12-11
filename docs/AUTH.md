# Autenticação (JWT)

**Base route**: `api/auth`
**Contexto**: emite o token JWT usado por todos os endpoints protegidos da API. Os endpoints de credenciais e de Active Directory não usam JWT; ver [CREDENTIALS_AD.md](CREDENTIALS_AD.md).

---

## Endpoints

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| `POST` | `api/auth/token` | anônimo | Gera access token e refresh token |
| `POST` | `api/auth/refresh` | anônimo | Troca um refresh token válido por um novo par |
| `GET` | `api/auth/me` | Bearer | Retorna dados do token atual |

### POST `api/auth/token`

```json
{ "username": "<usuario>", "password": "<senha>" }
```

**Resposta 200**

```json
{
  "accessToken": "eyJhbGciOiJIUzUxMiIs...",
  "refreshToken": "...",
  "expiresIn": 900,
  "refreshTokenExpiresIn": 604800
}
```

- `expiresIn` = `Jwt:AccessTokenExpirationInMinutes` × 60 (padrão 15 min → `900`).
- `refreshTokenExpiresIn` = `Jwt:RefreshTokenExpirationInDays` em segundos (padrão 7 dias → `604800`).
- Credenciais inválidas: `401 { "message": "Invalid credentials" }`.

### POST `api/auth/refresh`

```json
{ "refreshToken": "..." }
```

Devolve um novo par no mesmo formato e revoga o refresh token usado (rotação). Token desconhecido, expirado ou revogado: `401`.

### GET `api/auth/me`

```json
{
  "userId": "7c1f...",
  "role": "Admin",
  "scopes": ["ticket.write", "masterdata.read", "masterdata.write"],
  "expiresAt": "2026-12-11T15:30:00Z",
  "jti": "..."
}
```

---

## Token emitido

Assinatura `HS512` com `Jwt:SecretKey`, `iss` = `Jwt:Issuer`, `aud` = `Jwt:Audience`, sem tolerância de relógio (`ClockSkew = 0`).

Claims fixas em todo token:

| Claim | Valor |
|-------|-------|
| `role` | `Admin` |
| `scope` | `ticket.write`, `masterdata.read`, `masterdata.write` |

O middleware `TokenRevocationMiddleware` rejeita tokens cujo `jti` tenha sido revogado.

## Policies

| Policy | Exige | Usada em |
|--------|-------|----------|
| `TicketWrite` | scope `ticket.write` | Tickets (escrita), Toledo, confirmação de pesagem (rota sem `/v2`) |
| `MasterDataWrite` | scope `masterdata.write` | `POST` de produtos e contrapartes |
| `MasterDataRead` | scope `masterdata.read` | `GET` de produtos e contrapartes |
| `AdminOnly` | claim `role = Admin` | `GET api/functional-ack/outbox` |
| `[Authorize]` sem policy | qualquer token válido | FileManager, `GET api/tickets/status`, sandbox Toledo, `GET api/auth/me` |

---

## Pontos de atenção

- **Usuário único fixo no código.** `TokenService.ValidateCredentials` aceita apenas um par usuário/senha definido no código-fonte, sem consulta a banco ou AD. Todo token recebe todos os scopes e o papel `Admin`.
- **Refresh tokens e revogações ficam em memória** (`RefreshTokenRepository` e `TokenRevocationService` são singletons em memória). Reiniciar o App Pool invalida todos os refresh tokens; em mais de uma instância, cada uma tem a própria lista.
- O `userId` (`sub`) é um GUID novo a cada login, então não identifica o usuário entre sessões.

## Configuração

| Chave | Uso |
|-------|-----|
| `Jwt:Issuer` / `Jwt:Audience` | `Microled.As400.Auth` / `Microled.As400.Api` |
| `Jwt:SecretKey` | Chave de assinatura. Deve ser exclusiva por ambiente |
| `Jwt:AccessTokenExpirationInMinutes` | Padrão 15 |
| `Jwt:RefreshTokenExpirationInDays` | Padrão 7 |
| `Cors:AllowedOrigins` | Origens liberadas (com credenciais) |

---

↑ [Voltar à documentação](index.md)
