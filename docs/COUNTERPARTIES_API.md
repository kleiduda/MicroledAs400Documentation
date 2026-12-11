# Counterparties API (Contrapartes)

**Base route**: `api/counterparties`
**Auth**: JWT. `POST` exige `MasterDataWrite`; `GET` exige `MasterDataRead`. Ver [AUTH.md](AUTH.md).
**Contexto**: grava clientes, fornecedores e transportadoras recebidos do Chronos. Idempotência por `BusinessDocId`. A contraparte, os endereços e as referências fiscais são gravados numa única transação. Depois da gravação, a API envia um [Functional ACK](FUNCTIONAL_ACK.md) ao Chronos.

Exemplos de payload reais: `json-data/Clientes_Counterparty.json`, `json-data/Fornecedores_Counterparty.json` e `json-data/Transportadora_Counterparty.json`.

---

## Endpoints

| Método | Rota | Policy | Descrição |
|--------|------|--------|-----------|
| `POST` | `api/counterparties` | `MasterDataWrite` | Grava ou atualiza uma contraparte |
| `GET` | `api/counterparties?businessEntity=X&businessDocID=Y` | `MasterDataRead` | Consulta uma contraparte |
| `GET` | `api/counterparties/list?businessEntity=X&page=1&pageSize=50` | `MasterDataRead` | Lista paginada por `businessEntity` |

### POST `api/counterparties`

- **Body**: JSON com root `counterparty` (`functionalDocID`, `functionalAckIsRequired`, `data` com `addressList`, `fiscalReferenceList`, `categoryList`, `crossReferenceList` etc.).
- **Validação**: `counterparty.functionalDocID.businessDocID` obrigatório → senão `400 { "message": "BusinessDocID is required and cannot be empty" }`.
- **Fluxo**: `CounterpartyService.ReceiveAsync` → `SqlServerCounterpartyRepository.SaveAsync` (transação) → ACK assíncrono.
- **Resposta**: **`202 Accepted`** com `{ "correlationId": "<businessDocID>", "status": "received" }`. Erro inesperado: `500`.

Gravação:

1. `TB_COUNTERPARTIES`: `INSERT` se o `BusinessDocId` não existir, `UPDATE` se existir. O request inteiro vai em `RawPayload`.
2. `TB_COUNTERPARTY_ADDRESSES`: apaga todos os endereços da contraparte e insere os recebidos (REPLACE ALL).
3. `TB_COUNTERPARTY_FISCAL_REFERENCES`: mesma estratégia REPLACE ALL.

ACK enviado (fire-and-forget, não afeta a resposta HTTP):

| Situação | `Operation` | `status` no ACK |
|----------|-------------|-----------------|
| Contraparte nova | `CREATE` | `201` |
| Contraparte existente | `UPDATE` | `200` |
| Exceção na gravação | `CREATE`/`UPDATE` | `500` (com tipo e mensagem da exceção) |

### GET `api/counterparties`

Query `businessEntity` e `businessDocID`, ambos obrigatórios (`400` se faltar). Retorna a contraparte com endereços e referências fiscais, ou `404 { "message": "Counterparty not found" }`.

### GET `api/counterparties/list`

| Parâmetro | Regra |
|-----------|-------|
| `businessEntity` | Obrigatório |
| `page` | `>= 1` (padrão 1) |
| `pageSize` | `1` a `200` (padrão 50) |

Retorna `PagedResultDto<CounterpartyListItemDto>` ordenado por `CreatedAt DESC`.

---

## EntityType

O código interpreta `data.entityType` assim:

| Valor | Tipo |
|-------|------|
| `"1"` | Cliente |
| `"2"` | Fornecedor |
| `"5"` | Transportadora |

O valor recebido é gravado como veio em `TB_COUNTERPARTIES.EntityType`. Os payloads de exemplo em `json-data/` trazem códigos como `"FOR"`, que não estão no mapeamento acima (o tipo interno fica nulo, sem erro). Vale confirmar com o Chronos qual padrão é enviado em produção.

---

## Queries úteis

### Contraparte por BusinessDocId

```sql
SELECT Id, BusinessDocId, BusinessEntity, CounterpartyId, Name, EntityType, Status, CreatedAt, UpdatedAt
FROM TB_COUNTERPARTIES
WHERE BusinessDocId = 'CP_00000000013506';
```

### Listagem paginada

```sql
SELECT COUNT(1) AS Total FROM TB_COUNTERPARTIES WHERE BusinessEntity = 'PRC';

SELECT BusinessDocId, BusinessAppId, BusinessEntity, Name, EntityType, Status, CreatedAt
FROM TB_COUNTERPARTIES
WHERE BusinessEntity = 'PRC'
ORDER BY CreatedAt DESC
OFFSET 0 ROWS FETCH NEXT 50 ROWS ONLY;
```

### Endereços e referências fiscais

```sql
DECLARE @Id BIGINT = (SELECT Id FROM TB_COUNTERPARTIES WHERE BusinessDocId = 'CP_00000000013506');

SELECT * FROM TB_COUNTERPARTY_ADDRESSES         WHERE CounterpartyIdFk = @Id;
SELECT * FROM TB_COUNTERPARTY_FISCAL_REFERENCES WHERE CounterpartyIdFk = @Id;
```

### ACKs enviados para a contraparte

```sql
SELECT Id, Operation, StatusCode, Status, HttpStatusCode, ErrorMessage, CreatedAt
FROM TB_FUNCTIONAL_ACK_LOG
WHERE Source = 'Counterparty' AND BusinessDocID = 'CP_00000000013506'
ORDER BY CreatedAt DESC;
```

Tabelas: [database/SQLServer.Schema.md](database/SQLServer.Schema.md).

---

↑ [Voltar à documentação](index.md)
