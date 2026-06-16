# Recepção de Peso — API Microled

Documentação para consumo do endpoint de confirmação de pesagem enviada pela Toledo.

---

## Visão geral

| Item | Valor |
|------|-------|
| **Função no fluxo** | Recepção de peso (Toledo envia peso → Microled processa) |
| **Método** | `POST` |
| **URL** | `/api/toledo/weighing-confirmation` |
| **Content-Type** | `application/json` |
| **Autenticação** | Bearer Token (JWT) |

Após uma pesagem concluída na balança, a Toledo deve chamar este endpoint informando **placa**, **peso** e **identificador do ticket**.

---

## Autenticação

O endpoint exige token JWT com permissão de escrita de ticket (`ticket.write`).

### 1. Obter token

```http
POST /api/auth/token
Content-Type: application/json
```

**Body:**

```json
{
  "username": "<usuario>",
  "password": "<senha>"
}
```

**Resposta (200):**

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "...",
  "expiresIn": 3600,
  "refreshTokenExpiresIn": 86400
}
```

### 2. Enviar o peso

Incluir o token em todas as requisições:

```http
Authorization: Bearer {accessToken}
```

---

## Request

### Campos

| Campo no JSON | Tipo | Obrigatório | Descrição |
|---------------|------|-------------|-----------|
| `plate` | string | Sim | Placa do veículo (ex.: `ABC1D23`) |
| `weight` | number (decimal) | Sim | Peso confirmado pela balança. Deve ser **maior que zero** |
| `ticket` | string | Sim | Identificador do ticket no Guardian |

> **Mapeamento conceitual**
>
> | Conceito Toledo | Campo na API |
> |-----------------|--------------|
> | Placa | `plate` |
> | Peso | `weight` |
> | TicketID | `ticket` |

### Exemplo de request

```http
POST /api/toledo/weighing-confirmation
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

```json
{
  "plate": "ABC1D23",
  "weight": 32500.50,
  "ticket": "TCK-000123"
}
```

### Regras de validação

- `plate` — não pode ser vazio; será normalizado para **maiúsculas**
- `ticket` — não pode ser vazio
- `weight` — deve ser **> 0**
- Body JSON — obrigatório

---

## Response

### Sucesso (HTTP 200)

```json
{
  "success": true,
  "status": "Success",
  "data": {
    "message": "Weighing confirmation received successfully."
  },
  "warnings": [],
  "traceId": "0HN7..."
}
```

| Campo | Descrição |
|-------|-----------|
| `success` | `true` quando o peso foi aceito |
| `status` | `"Success"` em caso de sucesso |
| `data.message` | Mensagem de confirmação |
| `traceId` | Identificador para suporte/rastreio em logs |

### Erro de validação (HTTP 400)

Quando algum campo obrigatório está ausente ou inválido:

```json
{
  "success": false,
  "status": "ValidationError",
  "errorCode": "VALIDATION_ERROR",
  "errorMessage": "Plate is required.",
  "validationErrors": {
    "Plate": ["Plate is required."]
  },
  "warnings": [],
  "traceId": "0HN7..."
}
```

**Mensagens de validação possíveis:**

| Mensagem | Causa |
|----------|-------|
| `Request body is required.` | Body não enviado |
| `Plate is required.` | `plate` vazio ou ausente |
| `Ticket is required.` | `ticket` vazio ou ausente |
| `Weight must be greater than zero.` | `weight` ausente, zero ou negativo |

### Outros códigos HTTP

| HTTP | Situação |
|------|----------|
| `401 Unauthorized` | Token ausente, inválido ou expirado |
| `403 Forbidden` | Token sem permissão `ticket.write` |
| `500 Internal Server Error` | Erro inesperado no servidor |
| `502 Bad Gateway` | Erro técnico no processamento |

---

## Exemplo com cURL

```bash
# 1) Obter token
curl -s -X POST "https://{host}/api/auth/token" \
  -H "Content-Type: application/json" \
  -d '{"username":"usuario","password":"senha"}'

# 2) Enviar peso
curl -X POST "https://{host}/api/toledo/weighing-confirmation" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer {accessToken}" \
  -d '{
    "plate": "ABC1D23",
    "weight": 32500.50,
    "ticket": "TCK-000123"
  }'
```

Substitua `{host}` pela URL base do ambiente (homologação/produção).

---

## Observações para integração

1. **Nomes dos campos:** a API usa `plate`, `weight` e `ticket` em **camelCase** (padrão JSON da API). Nomes como `Placa`, `Peso` ou `TicketID` **não** são aceitos no momento.
2. **Formato do peso:** usar número decimal com ponto (ex.: `32500.50`), não string.
3. **Placa:** enviar sem espaços; a API converte para maiúsculas.
4. **Idempotência:** não há garantia de idempotência nesta versão — evitar reenvios duplicados sem controle do lado Toledo.
5. **Rastreio:** em caso de problema, informar o `traceId` retornado na resposta ao suporte Microled.

---

## Contato / suporte

Em falhas recorrentes, registrar:

- Data/hora da chamada
- `plate`, `ticket` e `weight` enviados
- HTTP status recebido
- Body completo da resposta (incluindo `traceId`)
