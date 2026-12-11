# Credenciais e Validação AD (migrado do WsChronos)

Endpoints que substituem o antigo web service `WsChronos/Autentica` (ASMX). **Não usam JWT**: a autenticação é feita por uma **chave mestra** no corpo da requisição (endpoints de credenciais) ou pela **própria senha do usuário de domínio** (endpoint de AD).

**Base routes**: `api/credentials` e `api/active-directory`

---

## 1. Consultar credenciais do banco (REDEXV2)

Usado por sistemas externos que precisam conectar direto no SQL Server e não têm as credenciais fixas.

**POST** `api/credentials/database`

```json
{ "masterKey": "<chave mestra>" }
```

**200 OK**

```json
{ "server": "<host do SQL Server>", "user": "<usuário>", "password": "<senha>" }
```

**401 Unauthorized** (chave errada)

```json
{ "message": "Invalid master key" }
```

Os valores vêm da mesma connection string que a API usa (`Persistence:SqlServer:ConnectionString`); não há segredo separado.

---

## 2. Criptografar / descriptografar texto

Mesmo algoritmo AES do WsChronos, compatível com valores já criptografados por ele.

**POST** `api/credentials/encrypt` | **POST** `api/credentials/decrypt`

```json
{ "text": "texto a processar", "masterKey": "<chave mestra>" }
```

**200 OK**

```json
{ "result": "..." }
```

- `400` se `text` vier vazio.
- `401` se `masterKey` não bater.

---

## 3. Validar usuário no Active Directory

Substitui o `ValidarUsuario` do WsChronos. **Não usa chave mestra**: a senha do usuário de domínio é a autenticação.

**POST** `api/active-directory/validate`

```json
{ "username": "usuario.dominio", "password": "senha-do-usuario" }
```

| HTTP | Body | Quando |
|------|------|--------|
| `200` | `{ "authorized": true }` | Credenciais válidas e conta ativa |
| `401` | `{ "authorized": false }` | Usuário ou senha inválidos, conta inativa ou não encontrada |
| `400` | | `username` ou `password` vazios |

Depende de `System.DirectoryServices`, que só funciona em Windows. Fora do Windows o endpoint sempre retorna `401`.

---

## Exemplos (curl)

```bash
curl -X POST "https://<host>/api/credentials/database" \
  -H "Content-Type: application/json" \
  -d '{"masterKey":"<chave mestra>"}'

curl -X POST "https://<host>/api/active-directory/validate" \
  -H "Content-Type: application/json" \
  -d '{"username":"usuario.dominio","password":"<senha>"}'
```

## Configuração

```json
"Crypto": { "MasterKey": "<chave>", "IV": "<iv>" },
"Ldap":   { "Server": "LDAP://<dominio>" }
```

## Observações

- A chave mestra é a mesma usada hoje pelos sistemas que consomem o WsChronos. Não foi trocada para não quebrar compatibilidade. Trocá-la invalida tudo o que já foi criptografado com a chave atual.
- `api/credentials/database` devolve a senha do banco em texto claro a quem tiver a chave mestra. Restrinja o acesso de rede a esse endpoint e não registre o body em logs.

---

↑ [Voltar à documentação](index.md)
