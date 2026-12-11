# Recepção de Peso — API Microled

Documentação para consumo do endpoint de confirmação de pesagem chamado pela Toledo. O que a API faz internamente com a chamada está em [toledo-weighing-confirmation-fluxo-interno.md](toledo-weighing-confirmation-fluxo-interno.md).

---

## Visão geral

| Item | Valor |
|------|-------|
| **Função no fluxo** | Recepção de peso (Toledo envia peso → Microled processa) |
| **Método** | `POST` |
| **URL** | `/api/toledo/weighing-confirmation` (com JWT) ou `/api/toledo/weighing-confirmation/v2` (sem autenticação) |
| **Content-Type** | `application/json` |

Após uma pesagem concluída na balança, a Toledo deve chamar este endpoint informando **placa**, **peso** e **código do ticket**. As duas rotas têm o mesmo comportamento; a única diferença é a autenticação.

| Rota | Autenticação |
|------|--------------|
| `/api/toledo/weighing-confirmation` | Bearer Token (JWT) com scope `ticket.write` |
| `/api/toledo/weighing-confirmation/v2` | Nenhuma (`AllowAnonymous`) |

---

## Autenticação (rota sem `/v2`)

### 1. Obter token

```http
POST /api/auth/token
Content-Type: application/json
```

```json
{ "username": "<usuario>", "password": "<senha>" }
```

**Resposta (200):**

```json
{
  "accessToken": "eyJhbGciOiJIUzUxMiIs...",
  "refreshToken": "...",
  "expiresIn": 900,
  "refreshTokenExpiresIn": 604800
}
```

O access token vale 15 minutos. Detalhes em [AUTH.md](AUTH.md).

### 2. Enviar o peso

```http
Authorization: Bearer {accessToken}
```

---

## Request

| Campo no JSON | Tipo | Obrigatório | Descrição |
|---------------|------|-------------|-----------|
| `plate` | string | Sim | Placa do veículo (ex.: `ABC1D23`) |
| `weight` | number (decimal) | Sim | Peso confirmado pela balança. Deve ser **maior que zero** |
| `ticket` | string | Sim | Código do ticket no Guardian (ex.: `0000095`) |

> **Mapeamento conceitual**
>
> | Conceito Toledo | Campo na API |
> |-----------------|--------------|
> | Placa | `plate` |
> | Peso | `weight` |
> | TicketID | `ticket` |

### Exemplo

```http
POST /api/toledo/weighing-confirmation
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzUxMiIs...
```

```json
{
  "plate": "CRY8819",
  "weight": 18830,
  "ticket": "0000095"
}
```

### Regras de validação

- `plate`: não pode ser vazio; é normalizado para **maiúsculas**.
- `ticket`: não pode ser vazio.
- `weight`: deve ser **> 0**.
- Body JSON obrigatório.

---

## Response

### Sucesso (HTTP 200)

```json
{
  "success": true,
  "status": "Success",
  "data": {
    "message": "Weighing confirmation processed successfully.",
    "fileManagerServer": "<hostname do servidor>",
    "fileManagerApiPath": "/api/filemanager/files",
    "fileStorageBasePath": "<pasta de armazenamento>",
    "ocrImageApiBaseUrl": "<URL da API de imagem OCR>"
  },
  "warnings": [],
  "traceId": "0HN7..."
}
```

Se o Guardian não devolver o ticket (ticket inexistente, Guardian fora do ar ou erro na consulta), a resposta **também é 200**, com:

```json
{ "data": { "message": "Weighing confirmation received. Toledo export returned no tickets." } }
```

Nesse caso o payload recebido fica gravado, mas OCR e pesagem não são registrados.

| Campo | Descrição |
|-------|-----------|
| `success` | `true` quando a chamada foi aceita |
| `status` | `"Success"` |
| `data.message` | Ver os dois casos acima |
| `traceId` | Identificador para suporte e rastreio em logs |

### Erro de validação (HTTP 400)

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

| Mensagem | Causa |
|----------|-------|
| `Request body is required.` | Body não enviado |
| `Plate is required.` | `plate` vazio ou ausente |
| `Ticket is required.` | `ticket` vazio ou ausente |
| `Weight must be greater than zero.` | `weight` ausente, zero ou negativo |

### Outros códigos HTTP

| HTTP | Situação |
|------|----------|
| `401 Unauthorized` | Token ausente, inválido ou expirado (só na rota sem `/v2`) |
| `403 Forbidden` | Token sem `ticket.write` (só na rota sem `/v2`) |
| `502 Bad Gateway` | Erro técnico no processamento (ex.: falha ao gravar no banco). `status = "TechnicalError"`, `errorCode = "UNEXPECTED_ERROR"` |

---

## Exemplo com cURL

```bash
# Rota autenticada
TOKEN=$(curl -s -X POST "https://{host}/api/auth/token" \
  -H "Content-Type: application/json" \
  -d '{"username":"<usuario>","password":"<senha>"}' | jq -r .accessToken)

curl -X POST "https://{host}/api/toledo/weighing-confirmation" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"plate":"CRY8819","weight":18830,"ticket":"0000095"}'

# Rota sem autenticação
curl -X POST "https://{host}/api/toledo/weighing-confirmation/v2" \
  -H "Content-Type: application/json" \
  -d '{"plate":"CRY8819","weight":18830,"ticket":"0000095"}'
```

Substitua `{host}` pela URL base do ambiente (homologação ou produção).

---

## Observações para integração

1. **Nomes dos campos:** `plate`, `weight` e `ticket` em **camelCase**. `Placa`, `Peso` ou `TicketID` **não** são aceitos.
2. **Formato do peso:** número decimal com ponto (ex.: `32500.50`), não string.
3. **Placa:** enviar sem espaços; a API converte para maiúsculas.
4. **Uma chamada por pesagem:** a API grava as imagens e leituras OCR **da pesagem atual** do ticket. Se uma chamada for perdida, as imagens daquela pesagem não são recuperadas na chamada seguinte.
5. **Idempotência:** não há. Reenviar a mesma pesagem grava as linhas de OCR e pesagem de novo.
6. **Rastreio:** em caso de problema, informe o `traceId` da resposta ao suporte Microled.

---

## Contato / suporte

Em falhas recorrentes, registrar:

- data e hora da chamada;
- `plate`, `ticket` e `weight` enviados;
- HTTP status recebido;
- body completo da resposta (incluindo `traceId`).

---

↑ [Voltar à documentação](index.md)
