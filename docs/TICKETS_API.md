# Tickets API (ShipmentTicket)

**Base route**: `api/tickets`
**Auth**: JWT. Escrita exige a policy `TicketWrite` (scope `ticket.write`). Ver [AUTH.md](AUTH.md).
**Contexto**: recebe tickets de remessa (ShipmentTicket) das fases **15 (entrada)** e **6 (saída)**, grava uma versão por envio e repassa o ticket **de forma síncrona** ao gateway Chronos. O retorno do Chronos chega depois, no endpoint de callback.

---

## Visão geral do fluxo

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente (AS400 / Integra)
    participant API as TicketsController + TicketService
    participant DB as SQL Server (REDEXV2)
    participant GW as Gateway Chronos (ShipmentTicket)

    alt POST /api/tickets/integra
        C->>API: { id, function, origem }
        API->>DB: FN_INTEGRA_TICKET_AS400 / _NF_AS400 / _PESO_AS400
        DB-->>API: dados do ticket, NFs e pesos
        API->>API: monta o ShipmentTicket
    else POST /api/tickets
        C->>API: ShipmentTicket completo
    end
    API->>DB: TB_TICKET (busca ou cria a raiz)
    API->>DB: INSERT TB_TICKET_VERSION (NumeroTentativa = próxima)
    API->>GW: POST sendTicket (x-Gateway-APIKey)
    alt gateway OK
        API->>DB: versão GatewaySendStatus = Sent / TB_TICKET.StatusAtual = Sent
        API-->>C: 202 Accepted { correlationId, status: "Accepted" }
    else gateway falhou
        API->>DB: versão GatewaySendStatus = Error / TB_TICKET.StatusAtual = Error
        API-->>C: 502 Bad Gateway
    end
    GW->>API: POST /api/tickets/callback (Functional ACK)
    API->>DB: versão CallbackStatus / TB_TICKET.StatusAtual = Success ou Error
```

> **Mudança importante:** versões anteriores desta doc descreviam `TB_TICKET_INTERFACE`, `TB_TICKET_RETURN_OUTBOX` e os workers `TicketProcessingWorker` / `TicketReturnOutboxWorker`. Esse desenho foi substituído pelo modelo versionado (`TB_TICKET` + `TB_TICKET_VERSION`) com envio síncrono ao gateway. As tabelas antigas continuam no banco, mas a API não grava mais nelas, e esses workers não existem no código.

---

## Endpoints

| Método | Rota | Policy | Descrição |
|--------|------|--------|-----------|
| `POST` | `api/tickets` | `TicketWrite` | Recebe o ShipmentTicket completo e envia ao gateway |
| `POST` | `api/tickets/integra` | `TicketWrite` | Monta o ShipmentTicket a partir das functions `FN_INTEGRA_TICKET_*` e envia ao gateway |
| `POST` | `api/tickets/callback` | `TicketWrite` | Recebe o Functional ACK do Chronos e atualiza a versão |
| `GET` | `api/tickets/status` | autenticado | **Não implementado** (responde 500) |
| `GET` | `api/tickets/return-status` | autenticado | **Não implementado** (responde 500) |

### POST `api/tickets`

**Body**: `ShipmentTicketRequestDto` (root `shipmentTicket`). Trecho com os campos validados:

```json
{
  "shipmentTicket": {
    "functionalDocID": {
      "businessAppID": "ASB",
      "businessEntity": "TCK",
      "businessDocID": "01-0107-0257-5200004",
      "originalBusinessDocID": "01-0107-0257-5200004",
      "userID": ""
    },
    "functionalAckIsRequired": "TRUE",
    "shipmentTicketHeader": {
      "targetApplications": { "targetApplication": [ { "code": "CRN" } ] }
    },
    "shipmentTicketData": {
      "companyCode": "01",
      "branchCode": "0107",
      "destination": "0257",
      "shipmentEvent": "RCD",
      "field": 15
    }
  }
}
```

O payload completo também aceita `commodityData`, `packaging`, `journey` (motorista, transportadora, veículo e placas), `shipmentWeights` e `shipmentDocument` (notas fiscais, quantidades e impostos). São os mesmos blocos montados pelo `POST api/tickets/integra`.

**Validações** (falha → `400 { "message": "..." }`):

| Regra | Mensagem |
|-------|----------|
| `businessDocID` ou `originalBusinessDocID` preenchido | `BusinessDocID or OriginalBusinessDocID is required` |
| `businessEntity` preenchido | `BusinessEntity is required and cannot be empty` |
| `field` igual a `6` ou `15` | `PhaseCode (field) must be 6 or 15` |
| `companyCode`, `branchCode` e `destination` preenchidos | `<Campo> is required and cannot be empty` |
| ao menos um `targetApplication.code` não vazio | `TargetApplication must contain at least one application with a non-empty code` |

**Id do documento:** a API usa `businessDocID` (ou, se vazio, `originalBusinessDocID`) como id composto `empresa-filial-depósito-ticket` e **sobrescreve os dois campos com esse mesmo valor** antes de enviar ao gateway. `functionalAckIsRequired` vazio vira `"FALSE"`.

**Respostas**:

| HTTP | Situação | Body |
|------|----------|------|
| `202 Accepted` | Versão gravada e enviada ao gateway | `{ "correlationId": "<businessDocID>", "status": "Accepted" }` |
| `400` | Validação | `{ "message": "..." }` |
| `401` / `403` | Token ausente ou sem `ticket.write` | |
| `502` | Gateway recusou ou ficou indisponível. A versão fica gravada com `GatewaySendStatus = Error` | `{ "message": "Failed to send ticket to gateway", "correlationId": "..." }` |
| `500` | Erro inesperado (ex.: banco) | `{ "message": "An error occurred while processing your request" }` |

### POST `api/tickets/integra`

Usado quando o ticket já está no REDEXV2: a API lê os dados nas functions do banco e monta o ShipmentTicket.

```json
{ "id": 12345, "function": 15, "origem": "R" }
```

| Campo | Descrição |
|-------|-----------|
| `id` | Id do registro de origem (`@IdRegistro` das functions) |
| `function` | `15` = entrada, `6` = saída |
| `origem` | Origem do registro, repassada às functions (obrigatória) |

Functions chamadas:

| Function | Parâmetros | Uso |
|----------|------------|-----|
| `dbo.FN_INTEGRA_TICKET_AS400` | `@IdRegistro, @Function, @Origem` | Cabeçalho, produto, embalagem, viagem, motorista, transportadora e placas. **Obrigatória** |
| `dbo.FN_INTEGRA_TICKET_NF_AS400` | `@IdRegistro, @Origem` | Notas fiscais (`shipmentDocument`). **Obrigatória (ao menos uma linha)** |
| `dbo.FN_INTEGRA_TICKET_PESO_AS400` | `@IdRegistro, @Function, @Origem` | Pesos (`shipmentWeights`). Opcional |

O `targetApplication.code` vem da coluna `targetApplication_code` da `FN_INTEGRA_TICKET_AS400`. Depois de montado, o ticket segue exatamente o fluxo do `POST api/tickets`.

| HTTP | Situação |
|------|----------|
| `202` | Igual ao `POST api/tickets` |
| `400` | `function` diferente de 6/15, `origem` vazia ou validação do ticket montado |
| `404` | `FN_INTEGRA_TICKET_AS400` sem linha (`No ticket data found...`) ou sem NF (`No NF data found...`) |
| `502` | Falha no gateway (`{ message, id, origem }`) |

### POST `api/tickets/callback`

Recebe o **Functional ACK** do Chronos, na mesma estrutura usada pelos ACKs de produto e contraparte ([FUNCTIONAL_ACK.md](FUNCTIONAL_ACK.md)).

```json
{
  "functionalAck": {
    "functionalDocID": {
      "businessAppID": "CRN",
      "businessEntity": "TCK",
      "businessDocID": "01-0107-0257-5200004",
      "originalBusinessDocID": "01-0107-0257-5200004",
      "userID": ""
    },
    "header": [
      { "ackBusinessApplication": "CRN", "origMessageID": "01-0107-0257-5200004", "status": "200" }
    ],
    "items": [
      {
        "lineItemAckList": {
          "lineItemAck": [
            {
              "returnMessageList": {
                "returnMessage": [
                  { "returnMessageType": "SUCCESS", "returnMessageCode": "200", "returnMessageText": "Ticket processado" }
                ]
              }
            }
          ]
        }
      }
    ]
  }
}
```

Processamento:

1. `businessDocID` é obrigatório. `originalBusinessDocID` também; se vier vazio, usa `header[0].origMessageID`.
2. Procura o ticket raiz em `TB_TICKET` por `OriginalBusinessDocId`, tentando a fase 6 e depois a 15, e a versão em `TB_TICKET_VERSION` por `TicketId` + `BusinessDocId`.
3. Calcula o status a partir de `header[0].status` e do primeiro `returnMessage` (`returnMessageCode`, `returnMessageType`, `returnMessageText`):
   - `Success` se algum valor for `200`, `SUCESSO` ou `SUCCESS`;
   - `Error` se algum valor for `ERRO`, `ERROR`, `FALHA` ou `FAILURE`, se houver qualquer outro valor preenchido, ou se o texto contiver "error";
   - `Success` se nada vier preenchido.
4. Grava na versão `CallbackStatus`, `CallbackPayloadJson` (payload inteiro), `CallbackCode`, `CallbackMessage` e `CallbackReceivedAt`, e copia o status para `TB_TICKET.StatusAtual`.

| HTTP | Situação |
|------|----------|
| `200` | `{ "message": "Callback processed successfully" }` |
| `400` | `businessDocID` ou `originalBusinessDocID` ausentes |
| `404` | Ticket ou versão não encontrados |
| `500` | Erro inesperado |

### GET `api/tickets/status` e `api/tickets/return-status`

Recebem `businessEntity` e `businessDocId` na query, mas o serviço lança `NotImplementedException` ("precisa ser refatorado para usar a nova estrutura de tabelas"). Hoje respondem **500**. Para consultar o estado, use as queries abaixo.

---

## Versionamento

- **`TB_TICKET`**: uma linha por `(OriginalBusinessDocId, PhaseCode)`. Guarda os dados de cabeçalho e o `StatusAtual`.
- **`TB_TICKET_VERSION`**: uma linha por envio. `NumeroTentativa` é sequencial por ticket (1, 2, 3...), com unique `(TicketId, NumeroTentativa)`. `RawPayloadJson` guarda exatamente o JSON enviado ao gateway.
- Reenviar o mesmo ticket cria uma **nova versão**; a anterior não é alterada.

### StatusAtual (TB_TICKET)

| Valor | Quando |
|-------|--------|
| `Pending` | Criado, ainda sem envio |
| `Sent` | Última versão enviada ao gateway |
| `Error` | Falha no envio ao gateway ou callback com erro |
| `Success` | Callback de sucesso |

### Campos de status da versão (TB_TICKET_VERSION)

| Campo | Valores usados hoje |
|-------|---------------------|
| `Status` | Sempre `Awaiting` (não é atualizado) |
| `GatewaySendStatus` | `Pending` → `Sent` ou `Error` |
| `CallbackStatus` | `Pending` → `Success` ou `Error` |
| `ReturnStatus` | Sempre `Pending` (sem uso) |

---

## Gateway Chronos

| Item | Valor |
|------|-------|
| URL | `ExternalServices:ShipmentTicketGateway:BaseUrl` + `SendTicketPath` (padrão `/gateway/ShipmentTicket/1/sendTicket`) |
| Método | `POST`, body = `RawPayloadJson` da versão |
| Header | `x-Gateway-APIKey` = `ExternalServices:ShipmentTicketGateway:ApiKey` |
| Timeout | `ExternalServices:ShipmentTicketGateway:TimeoutSeconds` (padrão 30) |
| Retry | **Nenhum**. Uma tentativa por request; o cliente reenvia se receber 502 |

---

## Queries úteis

### Ticket e versões por id do documento

```sql
SELECT t.Id, t.OriginalBusinessDocId, t.PhaseCode, t.StatusAtual, t.UpdatedAt,
       v.Id AS VersionId, v.NumeroTentativa, v.GatewaySendStatus, v.GatewaySendLastError,
       v.CallbackStatus, v.CallbackCode, v.CallbackMessage, v.CallbackReceivedAt
FROM TB_TICKET t
JOIN TB_TICKET_VERSION v ON v.TicketId = t.Id
WHERE t.OriginalBusinessDocId = '01-0107-0257-5200004'
ORDER BY t.PhaseCode, v.NumeroTentativa;
```

### Envios ao gateway com erro

```sql
SELECT TOP 50 t.OriginalBusinessDocId, t.PhaseCode, v.NumeroTentativa,
       v.GatewaySendLastError, v.GatewaySendLastAttemptAt
FROM TB_TICKET_VERSION v
JOIN TB_TICKET t ON t.Id = v.TicketId
WHERE v.GatewaySendStatus = 'Error'
ORDER BY v.GatewaySendLastAttemptAt DESC;
```

### Enviados ao gateway e ainda sem callback

```sql
SELECT t.OriginalBusinessDocId, t.PhaseCode, v.NumeroTentativa, v.GatewaySendSentAt
FROM TB_TICKET_VERSION v
JOIN TB_TICKET t ON t.Id = v.TicketId
WHERE v.GatewaySendStatus = 'Sent'
  AND v.CallbackStatus = 'Pending'
ORDER BY v.GatewaySendSentAt;
```

### Callbacks com erro

```sql
SELECT TOP 50 t.OriginalBusinessDocId, t.PhaseCode, v.NumeroTentativa,
       v.CallbackCode, v.CallbackMessage, v.CallbackReceivedAt
FROM TB_TICKET_VERSION v
JOIN TB_TICKET t ON t.Id = v.TicketId
WHERE v.CallbackStatus = 'Error'
ORDER BY v.CallbackReceivedAt DESC;
```

---

## Pontos de atenção

- `GET status` e `GET return-status` não funcionam (500).
- Sem retry automático para o gateway: a falha devolve 502 e depende de reenvio do cliente, que gera uma nova versão.
- O callback não informa a fase; a busca tenta a fase 6 antes da 15. Se o mesmo `OriginalBusinessDocId` existir nas duas fases com o mesmo `BusinessDocId`, a fase 6 é a atualizada.
- As chaves `TicketProcessing:*`, `TicketReturnWorker:*`, `TicketCallback:*` e `ExternalServices:TicketReturn:*` do `appsettings.json` não são lidas pelo código atual.

Tabelas: [database/SQLServer.Schema.md](database/SQLServer.Schema.md) (seções `TB_TICKET` e `TB_TICKET_VERSION`).

---

↑ [Voltar à documentação](index.md)
