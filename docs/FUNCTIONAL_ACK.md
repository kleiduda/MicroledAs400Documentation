# Functional Acknowledgement (Chronos)

## Visão geral

O Functional ACK é a confirmação que a API envia ao gateway Chronos depois de processar um cadastro recebido. É um mecanismo genérico, independente do domínio, usado hoje por:

| Fluxo | Serviço | `Source` | Envia ACK? |
|-------|---------|----------|------------|
| Produtos | `ProductService` | `Product` | Sim |
| Contrapartes | `CounterpartyService` | `Counterparty` | Sim |
| Tickets | `TicketService` | — | **Não**. No fluxo de tickets o Chronos é quem envia o ACK para a API (`POST api/tickets/callback`, ver [TICKETS_API.md](TICKETS_API.md)) |

### Componentes

| Componente | Responsabilidade |
|------------|------------------|
| `FunctionalAckContext` | Dados do request original (`BusinessEntity`, `BusinessDocID`, `OriginalBusinessDocID`, `BusinessAppID`, `UserID`, `FunctionalAckIsRequired`, `Operation`, `Source`) |
| `FunctionalAckResult` | Resultado do processamento (`Success`, `StatusCode`, `Message`, detalhes de validação ou exceção) |
| `IFunctionalAckBuilderGeneric` | Monta o payload a partir de contexto + resultado |
| `IFunctionalAckDispatcher` | Grava o log, envia e atualiza o log |
| `FunctionalAckHttpClient` | POST com retry (Polly) e header `x-Gateway-APIKey` |

---

## Fluxo

```mermaid
sequenceDiagram
    participant S as ProductService / CounterpartyService
    participant D as FunctionalAckDispatcher
    participant DB as TB_FUNCTIONAL_ACK_LOG
    participant GW as Gateway Chronos (FunctionalAck v3)

    S->>S: grava o cadastro
    S-)D: Task.Run(DispatchAsync) — não bloqueia a resposta
    alt functionalAckIsRequired = false
        D-->>S: não envia nada
    else
        D->>D: monta payload (ackBusinessApplication = "CRN")
        D->>DB: INSERT (Status = Pending)
        D->>GW: POST (até 3 retries: 2s, 4s, 8s)
        D->>DB: UPDATE Status = Sent ou Failed, HttpStatusCode, ErrorMessage
    end
```

1. O serviço grava o cadastro e dispara o ACK em `Task.Run` (fire-and-forget). Falha no ACK nunca muda a resposta HTTP do cadastro.
2. Se `functionalAckIsRequired` do request for `false`, nada é enviado nem gravado.
3. O dispatcher grava o log em `TB_FUNCTIONAL_ACK_LOG` com `Status = Pending`. Se o INSERT do log falhar, o envio continua mesmo assim.
4. Envia ao gateway e atualiza o log com o resultado.

### Status enviados

| Situação | `StatusCode` |
|----------|--------------|
| Registro novo | `201` |
| Registro atualizado | `200` |
| Erro de validação (produtos) | `400` |
| Exceção | `500` |

---

## Payload

`functionalAck.header[].ackBusinessApplication` é **sempre `"CRN"`**, independentemente de `targetApplications` ou `businessAppID` do request original. Se o request tiver vários `targetApplications`, o ACK terá um header por aplicação, todos com `"CRN"`.

```json
{
  "functionalAck": {
    "functionalDocID": {
      "businessAppID": "ASB",
      "businessEntity": "PRD",
      "businessDocID": "PROD-123",
      "originalBusinessDocID": "PROD-123",
      "userID": ""
    },
    "header": [
      {
        "ackBusinessApplication": "CRN",
        "origMessageID": "PROD-123",
        "originalBusinessObject": "AS400_PRODUCT",
        "originalBusinessOperation": "CREATE",
        "status": "201"
      }
    ],
    "items": [ ... ]
  }
}
```

---

## Envio HTTP

| Item | Valor |
|------|-------|
| URL | `ExternalServices:FunctionalAck:BaseUrl` + `ExternalServices:FunctionalAck:Path` |
| Headers | `x-Gateway-APIKey`, `Content-Type: application/json`, `Accept: application/json` |
| Timeout | `ExternalServices:FunctionalAck:TimeoutSeconds` (padrão 30) |
| Retry | 3 tentativas com backoff exponencial (2s, 4s, 8s) em 5xx, timeout e `HttpRequestException` |

A API key vem de `CHRONOS_GATEWAY_APIKEY` ou, se ausente, de `ExternalServices:FunctionalAck:ApiKey`.

### Validação na inicialização (fail-fast)

A API **não sobe** se:

- nenhuma das duas chaves de API key estiver configurada;
- `CHRONOS_ACK_BUSINESS_APPLICATION` (ou `ExternalServices:FunctionalAck:AckBusinessApplication`) estiver configurado com valor diferente de `CRN`.

> A mensagem de erro dessa validação, em `Program.cs`, imprime o valor esperado da API key. Isso expõe a chave em log de inicialização e deveria ser removido do código.

---

## Auditoria: TB_FUNCTIONAL_ACK_LOG

Cada envio gera uma linha:

| Coluna | Conteúdo |
|--------|----------|
| `BusinessEntity`, `BusinessDocID` | Documento confirmado |
| `Source` / `Operation` | `Product` ou `Counterparty` / `CREATE` ou `UPDATE` |
| `StatusCode` | Status enviado no ACK (`200`, `201`, `400`, `500`) |
| `AckUrl` | URL chamada |
| `PayloadJson` | Payload enviado |
| `Status` | `Pending` → `Sent` ou `Failed` |
| `HttpStatusCode`, `ErrorMessage` | Resultado HTTP |

```sql
SELECT TOP 50 Id, Source, Operation, BusinessDocID, StatusCode, Status, HttpStatusCode, ErrorMessage, CreatedAt
FROM TB_FUNCTIONAL_ACK_LOG
ORDER BY CreatedAt DESC;

-- Envios que falharam
SELECT * FROM TB_FUNCTIONAL_ACK_LOG WHERE Status = 'Failed' ORDER BY CreatedAt DESC;
```

---

## Outbox (legado)

Existe também a tabela `TB_FUNCTIONAL_ACK_OUTBOX` e o `FunctionalAckOutboxWorker`, de um desenho anterior com envio por fila.

- O worker está **desligado** (`AddHostedService` comentado em `Program.cs`) e nenhum fluxo atual enfileira mensagens.
- Continua disponível apenas a consulta administrativa:

`GET api/functional-ack/outbox?status=Pending&top=50` — policy `AdminOnly`, `top` limitado a 100. Retorna `Id`, `BusinessDocId`, `Status`, `AttemptCount`, `CreatedAt`, `LastAttemptAt`, `SentAt`.

---

## Testes

- `FunctionalAckBuilderTests`: `ackBusinessApplication` sempre `"CRN"`.
- `FunctionalAckBuilderGenericTests`: contexto + resultado → payload.
- `FunctionalAckDispatcherTests`: envio e auditoria.
- `FunctionalAckHttpClientTests` (integração): header `x-Gateway-APIKey` e payload.

---

↑ [Voltar à documentação](index.md)
