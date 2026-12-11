# Documentação Técnica - Schema SQL Server

## 1. Visão geral

Schema do banco **REDEXV2** (SQL Server) usado pela **Microled.As400.Api**. O banco guarda:

- **Cadastros recebidos do Chronos**: contrapartes e produtos.
- **Tickets de remessa** (ShipmentTicket) enviados ao Chronos, com versionamento.
- **Integração Toledo Guardian**: logs das chamadas SOAP, confirmações de pesagem, leituras OCR, pesagens e erros de operação.
- **Arquivos** gravados pelo FileManager.
- **Auditoria**: payloads JSON completos e log dos Functional ACKs.

### Observações

- **Sem migrations.** As tabelas são criadas por scripts SQL idempotentes em `scripts/` e `scripts/sqlserver/` no repositório da aplicação. Todos verificam a existência do objeto antes de criar ou alterar.
- **Objetos que já existiam no REDEXV2** e não têm script no repositório: `TB_UPLOADS`, `TB_ETAPA_PROCESSO`, `TB_TIPO_PROCESSO`, `TB_REGISTRO`, a sequence `dbo.Seq_TB_uploads`, o trigger `TR_NUMTICKET_TOLEDO` e as functions `FN_INTEGRA_TICKET_*`, `FN_TOLEDO_*`.
- Acesso via Dapper, uma conexão por chamada (`Persistence:SqlServer:ConnectionString`).

### Mapa de tabelas

| Área | Tabela | Script | Situação |
|------|--------|--------|----------|
| Contrapartes | `TB_COUNTERPARTIES` | `CreateCounterpartyTables.sql` | Em uso |
| | `TB_COUNTERPARTY_ADDRESSES` | `CreateCounterpartyTables.sql` | Em uso |
| | `TB_COUNTERPARTY_FISCAL_REFERENCES` | `CreateCounterpartyTables.sql` | Em uso |
| Produtos | `TB_PRODUCTS` | `008`, `012` | Em uso |
| | `TB_PRODUCT_PACKAGINGS` | `008` | Em uso |
| | `TB_PRODUCT_TARGET_APPLICATIONS` | `008` | Em uso |
| Functional ACK | `TB_FUNCTIONAL_ACK_LOG` | `009`, `010` | Em uso |
| | `TB_FUNCTIONAL_ACK_OUTBOX` | `002` | Legado (worker desligado) |
| Tickets | `TB_TICKET` | `015` | Em uso |
| | `TB_TICKET_VERSION` | `015`, `016`, `017` | Em uso |
| | `TB_TICKET_INTERFACE` | `003`, `006`, `007`, `012`, `014` | Legado (não é mais gravada) |
| | `TB_TICKET_RETURN_OUTBOX` | `005` | Legado (não é mais gravada) |
| Arquivos | `TB_FILES` | `011` | Em uso |
| Toledo | `TB_TOLEDO_TICKET_LOG` | `018`, `020` | Em uso |
| | `TB_TOLEDO_VEICULO_LOG` | `022` | Em uso |
| | `TB_TOLEDO_PESAGEM_CONFIRMACAO` | `019` | Em uso |
| | `TB_TOLEDO_OCR` | `019`, `023` | Em uso |
| | `TB_TOLEDO_PESAGEM` | `019`, `023`, `026` | Em uso |
| | `TB_TOLEDO_ERROS_EXPORTA_TICKET` | `021`, `024`, `025` | Em uso |
| Toledo (pré-existente) | `TB_UPLOADS` | — | Em uso (imagens OCR) |

---

## 2. Convenções

### 2.1 Nomenclatura

- Tabelas com prefixo `TB_` em UPPER_CASE.
- Tabelas da API (contrapartes, produtos, tickets, ACK, arquivos, logs Toledo): PK `Id BIGINT IDENTITY(1,1)` (exceto `TB_FILES`, `UNIQUEIDENTIFIER`), colunas em PascalCase, FKs com sufixo `Fk` ou `Id`.
- Tabelas Toledo no padrão do REDEXV2 (`TB_TOLEDO_PESAGEM_CONFIRMACAO`, `_OCR`, `_PESAGEM`, `_ERROS_EXPORTA_TICKET`): PK `AUTONUM`, colunas em UPPER_CASE.
- Datas em `DATETIME2` UTC (`SYSUTCDATETIME()`), exceto as tabelas Toledo no padrão REDEXV2, que usam `DATETIME` (ver observações em cada uma).
- JSON em `NVARCHAR(MAX)`.

### 2.2 Integridade

- FKs com `ON DELETE CASCADE` nas tabelas filhas.
- Unique keys garantem a idempotência (ver 2.3).

### 2.3 Idempotência

| Tabela | Chave |
|--------|-------|
| `TB_COUNTERPARTIES` | `BusinessDocId` |
| `TB_PRODUCTS` | `MasterDataID` |
| `TB_TICKET` | `(OriginalBusinessDocId, PhaseCode)` |
| `TB_TICKET_VERSION` | `(TicketId, NumeroTentativa)`: cada envio é uma nova versão |
| `TB_TOLEDO_ERROS_EXPORTA_TICKET` | `TICKET_CODIGO` + `GUID_ERRO` (verificado no código e por `UK_ERROR_EXPORTA_TICKET`) |
| Demais tabelas Toledo | Nenhuma: cada chamada grava novas linhas |

### 2.4 Auditoria

- `RawPayload` / `RawPayloadJson` / `PayloadJson` / `CallbackPayloadJson`: JSON completo recebido ou enviado.
- `XmlEnviado` / `RetornoToledo`: envelope SOAP enviado e retorno do Guardian serializado.
- `LastError` / `ErrorMessage` / `*LastError`: até 2000 caracteres.

---

## 3. Contrapartes

### 3.1 TB_COUNTERPARTIES

Contraparte principal (cliente, fornecedor, transportadora) recebida em `POST /api/counterparties`.

Índices: `PK_TB_COUNTERPARTIES`, `UQ_TB_COUNTERPARTIES_BusinessDocId` (unique), `IX_TB_COUNTERPARTIES_CounterpartyId`, `IX_TB_COUNTERPARTIES_EntityType`.

| Campo | Tipo | Null | Default | Descrição |
|------|------|------|---------|-----------|
| Id | BIGINT | NOT NULL | IDENTITY | PK |
| BusinessDocId | VARCHAR(100) | NOT NULL | | Chave de idempotência e `correlationId` |
| BusinessAppId | VARCHAR(20) | NULL | | Aplicação de origem (ex.: `ASB`) |
| BusinessEntity | VARCHAR(20) | NULL | | Entidade de negócio (ex.: `PRC`) |
| OriginalBusinessDocId | VARCHAR(100) | NULL | | Id original do documento |
| CounterpartyId | VARCHAR(50) | NULL | | Id da contraparte na origem |
| EntityType | VARCHAR(10) | NULL | | Tipo recebido (`1` cliente, `2` fornecedor, `5` transportadora) |
| Name / LocalName / SearchName | VARCHAR(200) | NULL | | Nomes |
| ReferenceCode | VARCHAR(50) | NULL | | Código de referência |
| IsDeleted | BIT | NOT NULL | 0 | Exclusão lógica |
| Source | VARCHAR(20) | NULL | | Origem do cadastro |
| Status | VARCHAR(30) | NOT NULL | `Received` | Status do registro |
| CreatedAt | DATETIME2 | NOT NULL | SYSUTCDATETIME() | |
| UpdatedAt | DATETIME2 | NULL | | |
| RawPayload | NVARCHAR(MAX) | NULL | | Request completo |

### 3.2 TB_COUNTERPARTY_ADDRESSES

Endereços da contraparte. Gravados com REPLACE ALL (apaga e reinsere). FK `CounterpartyIdFk` → `TB_COUNTERPARTIES.Id` (cascade), índice `IX_TB_COUNTERPARTY_ADDRESSES_CounterpartyIdFk`.

| Campo | Tipo | Null | Descrição |
|------|------|------|-----------|
| Id | BIGINT | NOT NULL | PK |
| CounterpartyIdFk | BIGINT | NOT NULL | FK |
| AddressTypeCode / AddressTypeName | VARCHAR(10) / VARCHAR(50) | NULL | Tipo (ex.: `1` / `PRINCIPAL`) |
| Phone / Fax | VARCHAR(30) | NULL | |
| AddrLine1 / AddrLine2 | VARCHAR(200) | NULL | Logradouro e complemento |
| CityCode | VARCHAR(30) | NULL | Código IBGE da cidade |
| ZipCode | VARCHAR(20) | NULL | CEP |
| State | VARCHAR(10) | NULL | UF |
| District | VARCHAR(100) | NULL | Bairro |
| IsMainAddress / IsDeleted | BIT | NOT NULL | Default 0 |
| CreatedAt | DATETIME2 | NOT NULL | |

### 3.3 TB_COUNTERPARTY_FISCAL_REFERENCES

Referências fiscais (CNPJ/CPF, IE). REPLACE ALL. FK `CounterpartyIdFk` (cascade); índices na FK e em `FiscalNumber`.

| Campo | Tipo | Null | Descrição |
|------|------|------|-----------|
| Id | BIGINT | NOT NULL | PK |
| CounterpartyIdFk | BIGINT | NOT NULL | FK |
| FiscalReferenceTypeCode | VARCHAR(10) | NULL | `BR1`, `BR3`... |
| FiscalReferenceTypeName | VARCHAR(50) | NULL | `CNPJ/CPF`, `IE`... |
| FiscalNumber | VARCHAR(30) | NULL | Número |
| CreatedAt | DATETIME2 | NOT NULL | |

---

## 4. Produtos

### 4.1 TB_PRODUCTS

Produto (commodity) recebido em `POST /api/v1/products`. Unique `UQ_TB_PRODUCTS_MasterDataID`.

| Campo | Tipo | Null | Default | Descrição |
|------|------|------|---------|-----------|
| Id | BIGINT | NOT NULL | IDENTITY | PK |
| MasterDataID | VARCHAR(50) | NOT NULL | | Chave de idempotência |
| ReferenceCode | VARCHAR(50) | NOT NULL | | NCM |
| ShortName | VARCHAR(200) | NOT NULL | | |
| Name | VARCHAR(500) | NOT NULL | | |
| Platform / SplitValuation | VARCHAR(100) | NULL | | |
| IsDeleted | BIT | NOT NULL | 0 | |
| ProductGroupProductId | VARCHAR(50) | NOT NULL | | Grupo do produto |
| ProductGroupReferenceCode / ProductGroupMasterDataID | VARCHAR(50) | NULL | | |
| BusinessDocID / OriginalBusinessDocID | VARCHAR(100) | NOT NULL | | |
| BusinessAppID / BusinessEntity | VARCHAR(50) | NOT NULL | | |
| UserID | VARCHAR(100) | NULL | | |
| FunctionalAckIsRequired | VARCHAR(20) | NOT NULL | `TRUE` | Alterado de BIT para texto no script `012` |
| CreatedAt | DATETIME2 | NOT NULL | SYSUTCDATETIME() | |
| UpdatedAt | DATETIME2 | NULL | | |

### 4.2 TB_PRODUCT_PACKAGINGS

Embalagens do produto. FK `ProductId` → `TB_PRODUCTS.Id` (cascade). Unique `(ProductId, Code, WeightUnitCode)`. REPLACE ALL na atualização.

| Campo | Tipo | Null |
|------|------|------|
| Id | BIGINT | NOT NULL |
| ProductId | BIGINT | NOT NULL |
| Code | VARCHAR(20) | NOT NULL |
| Name | VARCHAR(200) | NOT NULL |
| ShortName | VARCHAR(50) | NOT NULL |
| Weight / UnitConversionFactor | VARCHAR(30) | NOT NULL |
| WeightUnitCode | VARCHAR(20) | NOT NULL |
| CreatedAt / UpdatedAt | DATETIME2 | NOT NULL / NULL |

### 4.3 TB_PRODUCT_TARGET_APPLICATIONS

Aplicações-alvo do produto (`targetApplications`). FK `ProductId` (cascade). Unique `(ProductId, ApplicationCode)`.

| Campo | Tipo | Null |
|------|------|------|
| Id | BIGINT | NOT NULL |
| ProductId | BIGINT | NOT NULL |
| ApplicationCode | VARCHAR(50) | NOT NULL |
| CreatedAt / UpdatedAt | DATETIME2 | NOT NULL / NULL |

---

## 5. Functional ACK

### 5.1 TB_FUNCTIONAL_ACK_LOG

Uma linha por ACK enviado ao Chronos (produtos e contrapartes). Ver [FUNCTIONAL_ACK.md](../FUNCTIONAL_ACK.md).

Índices: `IX_TB_FUNCTIONAL_ACK_LOG_BusinessDocID`, `IX_TB_FUNCTIONAL_ACK_LOG_Status (Status, CreatedAt)`, `IX_TB_FUNCTIONAL_ACK_LOG_Source_Operation (Source, Operation, CreatedAt DESC)`.

| Campo | Tipo | Null | Default | Descrição |
|------|------|------|---------|-----------|
| Id | BIGINT | NOT NULL | IDENTITY | PK |
| BusinessEntity | VARCHAR(50) | NOT NULL | | |
| BusinessDocID | VARCHAR(100) | NOT NULL | | Documento confirmado |
| Source | VARCHAR(50) | NOT NULL | `Unknown` | `Product`, `Counterparty` |
| Operation | VARCHAR(20) | NOT NULL | `UNKNOWN` | `CREATE`, `UPDATE` |
| StatusCode | VARCHAR(10) | NOT NULL | `200` | Status enviado no ACK |
| AckUrl | VARCHAR(500) | NOT NULL | | URL chamada |
| PayloadJson | NVARCHAR(MAX) | NULL | | Payload enviado |
| Status | VARCHAR(20) | NOT NULL | `Pending` | `Pending`, `Sent`, `Failed` |
| HttpStatusCode | INT | NULL | | Resposta HTTP |
| ErrorMessage | NVARCHAR(2000) | NULL | | |
| CreatedAt / UpdatedAt | DATETIME2 | NOT NULL | SYSUTCDATETIME() | |

### 5.2 TB_FUNCTIONAL_ACK_OUTBOX (legado)

Outbox de um desenho anterior de envio por fila. O `FunctionalAckOutboxWorker` está desligado e nenhum fluxo grava nela. Só é lida por `GET /api/functional-ack/outbox`.

Colunas: `Id`, `BusinessDocId`, `PayloadJson`, `TargetUrl`, `Status` (`Pending`/`Sending`/`Sent`/`Error`), `AttemptCount`, `CreatedAt`, `LastAttemptAt`, `SentAt`, `LastError`.

---

## 6. Tickets (ShipmentTicket)

Ver [TICKETS_API.md](../TICKETS_API.md) para o fluxo.

### 6.1 TB_TICKET

Raiz do ticket: uma linha por `(OriginalBusinessDocId, PhaseCode)`.

Índices: `UQ_TB_TICKET_OriginalBusinessDocId_PhaseCode` (unique), `IX_TB_TICKET_StatusAtual`.

| Campo | Tipo | Null | Default | Descrição |
|------|------|------|---------|-----------|
| Id | BIGINT | NOT NULL | IDENTITY | PK |
| OriginalBusinessDocId | VARCHAR(100) | NOT NULL | | Id composto empresa-filial-depósito-ticket |
| BusinessEntity | VARCHAR(50) | NOT NULL | `TCK` | |
| CompanyCode / BranchCode / DestinationCode | VARCHAR(20) | NOT NULL | | |
| PhaseCode | INT | NOT NULL | | `15` entrada, `6` saída |
| ShipmentEvent | VARCHAR(20) | NOT NULL | | |
| FunctionalAckIsRequired | VARCHAR(20) | NOT NULL | `FALSE` | |
| TargetApplicationCode | VARCHAR(20) | NOT NULL | `AS400` | Primeiro `targetApplication.code` do request |
| StatusAtual | VARCHAR(20) | NOT NULL | `Pending` | `Pending`, `Sent`, `Error`, `Success` |
| CreatedAt / UpdatedAt | DATETIME2 | NOT NULL | SYSUTCDATETIME() | |

### 6.2 TB_TICKET_VERSION

Uma linha por envio do ticket ao gateway. FK `TicketId` → `TB_TICKET.Id` (cascade).

Índices: `UQ_TB_TICKET_VERSION_TicketId_NumeroTentativa` (unique), `IX_TB_TICKET_VERSION_TicketId_NumeroTentativa (TicketId, NumeroTentativa DESC)`, `IX_TB_TICKET_VERSION_Status`, `IX_TB_TICKET_VERSION_GatewaySendStatus`.

| Campo | Tipo | Null | Default | Descrição |
|------|------|------|---------|-----------|
| Id | BIGINT | NOT NULL | IDENTITY | PK |
| TicketId | BIGINT | NOT NULL | | FK |
| BusinessDocId | VARCHAR(100) | NOT NULL | | Id enviado ao gateway (era INT antes do script `016`) |
| NumeroTentativa | INT | NOT NULL | 1 | Sequencial por ticket |
| RawPayloadJson | NVARCHAR(MAX) | NOT NULL | | JSON exato enviado ao gateway |
| Status | VARCHAR(20) | NOT NULL | `Awaiting` | Não é atualizado pelo código atual |
| AttemptCount / LastError | INT / NVARCHAR(2000) | | 0 | Sem uso atual |
| GatewaySendStatus | VARCHAR(20) | NOT NULL | `Pending` | `Pending`, `Sent`, `Error` |
| GatewaySendAttemptCount | INT | NOT NULL | 0 | |
| GatewaySendLastError | NVARCHAR(2000) | NULL | | |
| GatewaySendLastAttemptAt / GatewaySendSentAt | DATETIME2 | NULL | | |
| CallbackStatus | VARCHAR(20) | NOT NULL | `Pending` | `Pending`, `Success`, `Error` |
| CallbackReceivedAt | DATETIME2 | NULL | | |
| CallbackPayloadJson | NVARCHAR(MAX) | NULL | | Functional ACK recebido |
| CallbackMessage | NVARCHAR(2000) | NULL | | `returnMessageText` |
| CallbackCode | VARCHAR(50) | NULL | | `returnMessageCode` |
| ReturnStatus, ReturnAttemptCount, ReturnLastError, ReturnSentAt, ReturnLastAttemptAt | | | `Pending` / 0 | Sem uso atual |
| CreatedAt / UpdatedAt | DATETIME2 | NOT NULL | SYSUTCDATETIME() | |

### 6.3 TB_TICKET_INTERFACE (legado)

Tabela do desenho anterior (uma linha por `(BusinessEntity, BusinessDocId, PhaseCode)`, processada por worker). **A API não grava mais nela.** Mantida no banco com o histórico.

Estado final do schema: colunas de status principal (`Status`, `AttemptCount`, `LastError`), de retorno (`Return*`), de envio ao gateway (`GatewaySend*`) e de callback (`Callback*`), mais `RawPayloadJson`, `FunctionalAckIsRequired VARCHAR(20)` (script `012`) e `OriginalBusinessDocId VARCHAR(100) NOT NULL` (script `014`). O unique atual é `UQ_TB_TICKET_INTERFACE_BusinessEntity_OriginalBusinessDocId_BusinessDocId_PhaseCode`.

### 6.4 TB_TICKET_RETURN_OUTBOX (legado)

Outbox de retorno de ticket do desenho anterior. Sem uso. Colunas: `Id`, `BusinessEntity`, `BusinessDocId`, `PhaseCode`, `PayloadJson`, `TargetUrl`, `Status`, `AttemptCount`, `CreatedAt`, `LastAttemptAt`, `SentAt`, `LastError`.

---

## 7. Arquivos

### 7.1 TB_FILES

Metadados dos arquivos gravados pelo FileManager (API e imagens OCR da Toledo). Ver [FILEMANAGER.md](../FILEMANAGER.md).

Índices: `IX_TB_FILES_StoredPath`, `IX_TB_FILES_CreatedAt (DESC)`.

| Campo | Tipo | Null | Default | Descrição |
|------|------|------|---------|-----------|
| Id | UNIQUEIDENTIFIER | NOT NULL | | PK |
| FileName | NVARCHAR(500) | NOT NULL | | |
| FileType | VARCHAR(20) | NOT NULL | | `XML`, `PDF`, `JPEG`, `CSV` |
| RelativePath | NVARCHAR(1000) | NOT NULL | | Pasta relativa (ex.: `UPLOADS/TOLEDO_OCR/TCK_0000095`) |
| StoredPath | NVARCHAR(2000) | NOT NULL | | Caminho físico completo |
| SizeInBytes | BIGINT | NOT NULL | | |
| Sha256 | VARCHAR(64) | NULL | | |
| CreatedAt | DATETIME2 | NOT NULL | SYSUTCDATETIME() | |
| CreatedBy | NVARCHAR(200) | NULL | | |
| IsDeleted | BIT | NOT NULL | 0 | |

---

## 8. Toledo Guardian

Ver [toledo-integration.md](../toledo-integration.md) e [toledo-weighing-confirmation-fluxo-interno.md](../toledo-weighing-confirmation-fluxo-interno.md) para a origem de cada coluna.

### 8.1 TB_TOLEDO_TICKET_LOG

Log das chamadas SOAP de ticket. Índices: `IdRegistro`, `(Status, CreatedAt)`, `(TipoRequisicao, CreatedAt DESC)`.

| Campo | Tipo | Null | Default | Descrição |
|------|------|------|---------|-----------|
| Id | BIGINT | NOT NULL | IDENTITY | PK |
| IdRegistro | INT | NOT NULL | | Id do registro de origem; em `ExportaTicketParametro` é o `AUTONUM` de `TB_TOLEDO_PESAGEM_CONFIRMACAO` |
| TipoRequisicao | VARCHAR(50) | NOT NULL | `Unknown` | `CadastraTicketGuardian`, `TrocaFluxoTicket`, `ExportaTicketParametro` |
| XmlEnviado | NVARCHAR(MAX) | NULL | | Envelope SOAP |
| Status | VARCHAR(30) | NOT NULL | `Pending` | `Pending`, `Sent`, `Failed` (cadastro/troca); `Success`, `Error`, `Exception` (exportação) |
| RetornoToledo | NVARCHAR(MAX) | NULL | | Retorno serializado em JSON |
| ErrorCode | VARCHAR(50) | NULL | | |
| ErrorMessage | NVARCHAR(2000) | NULL | | |
| CreatedAt / UpdatedAt | DATETIME2 | NOT NULL | SYSUTCDATETIME() | |

Trigger `TR_NUMTICKET_TOLEDO` (fora do repositório): quando `TipoRequisicao = 'CadastraTicketGuardian'`, grava `TB_REGISTRO.TICKET_TOLEDO`.

### 8.2 TB_TOLEDO_VEICULO_LOG

Log das chamadas SOAP de veículo. Índice `(PlacaVeiculo, CreatedAt DESC)`.

| Campo | Tipo | Null | Default | Descrição |
|------|------|------|---------|-----------|
| Id | BIGINT | NOT NULL | IDENTITY | PK |
| PlacaVeiculo | VARCHAR(8) | NOT NULL | | |
| PlacaCarreta | VARCHAR(8) | NULL | | |
| Codigo | VARCHAR(20) | NULL | | Código do veículo no Guardian |
| Acao | CHAR(1) | NULL | | `C` cadastro, `A` alteração (nulo na consulta) |
| TipoRequisicao | VARCHAR(50) | NOT NULL | `Unknown` | `CadastraVeiculoGuardian`, `AlteraVeiculoGuardian`, `ConsultaVeiculoGuardian` |
| XmlEnviado / RetornoToledo | NVARCHAR(MAX) | NULL | | |
| Status | VARCHAR(30) | NOT NULL | `Pending` | `Pending`, `Sent`, `Failed` |
| ErrorCode / ErrorMessage | VARCHAR(50) / NVARCHAR(2000) | NULL | | |
| CreatedAt / UpdatedAt | DATETIME2 | NOT NULL | SYSUTCDATETIME() | |

### 8.3 TB_TOLEDO_PESAGEM_CONFIRMACAO

Payload recebido em `POST /api/toledo/weighing-confirmation`. Uma linha por chamada.

| Campo | Tipo | Null | Descrição |
|------|------|------|-----------|
| AUTONUM | BIGINT IDENTITY | NOT NULL | PK |
| PLATE | VARCHAR(20) | NULL | Placa normalizada |
| WEIGHT | DECIMAL(18,3) | NULL | Peso recebido |
| TICKET | VARCHAR(50) | NULL | Código do ticket recebido |
| DATA_RECEBIMENTO | DATETIME | NULL | UTC |

### 8.4 TB_TOLEDO_OCR

Uma linha por leitura OCR **da operação atual** do ticket.

| Campo | Tipo | Null | Descrição |
|------|------|------|-----------|
| AUTONUM | BIGINT IDENTITY | NOT NULL | PK |
| TICKETID / SEQUENCIAL | BIGINT | NULL | `Sequencial` do ticket no Guardian (mesmo valor nas duas) |
| DATA | DATETIME | NULL | Data da leitura |
| PONTODECONTROLE | VARCHAR(20) | NULL | Ponto de controle da operação (ex.: `B2`) |
| PLACAOCR | VARCHAR(20) | NULL | Placa lida; em leitura de contêiner, o número do contêiner. Era VARBINARY antes do script `023` |
| PLACACONVERGENTE | BIT | NULL | Placa OCR igual à placa recebida |
| CODIGOOPERACAO | VARCHAR(20) | NULL | `2` pesagem inicial, `3` pesagem final |
| TIPODAPLACA | INT | NULL | `303712` carreta, `303713` cavalo, `306772` contêiner, `312818` reboque |
| SEQUENCIALOPERACAOTICKET | INT | NULL | Sequencial da operação |

### 8.5 TB_TOLEDO_PESAGEM

Uma linha por confirmação de pesagem processada.

| Campo | Tipo | Null | Descrição |
|------|------|------|-----------|
| AUTONUM | BIGINT IDENTITY | NOT NULL | PK |
| TICKETID / SEQUENCIAL | BIGINT | NULL | `Sequencial` do ticket |
| DATA | DATETIME | NULL | Data da pesagem |
| PONTODECONTROLE | VARCHAR(20) | NULL | Último ponto que não é pré-cadastro |
| PLACAOCR | VARCHAR(20) | NULL | **Placa recebida da Toledo** |
| PLACACONVERGENTE | BIT | NULL | `PlacaCarreta` igual à placa recebida |
| CODIGOOPERACAO | VARCHAR(20) | NULL | Código da operação |
| TIPODAPLACA | INT | NULL | Fixo `303713` |
| SEQUENCIALOPERACAOTICKET | INT | NULL | Sequencial da operação atual |
| PESO | DECIMAL(18,3) | NULL | Peso da operação no Guardian; sem peso no XML, o peso recebido (script `026`) |

### 8.6 TB_TOLEDO_ERROS_EXPORTA_TICKET

Erros de operação (`ErrosOperacoesTicket`) retornados pelo Guardian. Usados na liberação de ticket OCR NOK. Índice `(TICKETID, TICKET_CODIGO)`; sem duplicidade por `TICKET_CODIGO` + `GUID_ERRO`.

| Campo | Tipo | Null | Descrição |
|------|------|------|-----------|
| AUTONUM | BIGINT IDENTITY | NOT NULL | PK |
| TICKETID | BIGINT | NULL | `Sequencial` do ticket |
| TICKET_CODIGO | VARCHAR(50) | NULL | Código do ticket |
| TIPO_ERRO | INT | NULL | |
| CODIGO_ERRO | VARCHAR(50) | NULL | `CodigoErroOperacao` |
| GUID_ERRO | VARCHAR(50) | NULL | GUID do erro no Guardian |
| OBSERVACAO | NVARCHAR(1000) | NULL | |
| MOTIVO | INT | NULL | `MotivoErroOperacao` |
| CODIGOOPERACAO | VARCHAR(20) | NULL | Operação onde o erro ocorreu (script `024`) |
| PLACAOCR | VARCHAR(20) | NULL | Placa OCR da operação (script `025`) |
| DATA_GRAVACAO | DATETIME | NULL | UTC |

### 8.7 TB_UPLOADS (pré-existente)

Tabela do REDEXV2, sem script no repositório. A confirmação de pesagem grava uma linha por imagem OCR:

| Coluna | Valor gravado |
|--------|---------------|
| `AUTONUM_UPLOAD` | `NEXT VALUE FOR dbo.Seq_TB_uploads` |
| `AUTONUM_REFERENCIA` | `Sequencial` do ticket (= `TB_REGISTRO.TICKET_TOLEDO`) |
| `AUTONUM_TIPO_PROCESSO` | `50` entrada (GATE_ENT) / `51` saída (GATE_SAI) |
| `AUTONUM_ETAPA_PROCESSO` | Etapa por tipo de placa (`TB_ETAPA_PROCESSO`) |
| `ARQUIVO`, `EXTENSAO`, `DIRETORIO`, `JSON_RETORNO` | Arquivo e retorno do FileManager |
| `DATA_UPLOAD` | `GETDATE()` (hora local) |

A view `VW_TOLEDO_FOTOS_OCR` liga essas fotos ao registro por `TB_UPLOADS.AUTONUM_REFERENCIA = TB_REGISTRO.TICKET_TOLEDO`.

---

## 9. Functions do REDEXV2 usadas pela API

| Function | Parâmetros | Usada em |
|----------|------------|----------|
| `FN_INTEGRA_TICKET_AS400` | `@IdRegistro, @Function, @Origem` | `POST /api/tickets/integra` |
| `FN_INTEGRA_TICKET_NF_AS400` | `@IdRegistro, @Origem` | `POST /api/tickets/integra` |
| `FN_INTEGRA_TICKET_PESO_AS400` | `@IdRegistro, @Function, @Origem` | `POST /api/tickets/integra` |
| `FN_TOLEDO_CadastraTicketGuardian` | `@IdRegistro` | `POST /api/toledo/tickets` |
| `FN_TOLEDO_CadastraTicketGuardian_cntr` | `@IdRegistro` | `POST /api/toledo/tickets` (contêineres) |
| `FN_TOLEDO_TROCA_FLUXO` | `@IdRegistro` | `POST /api/toledo/tickets/troca-fluxo` |
| `FN_TOLEDO_CAD_VEICULO` | `@Placa, @Carreta, @Acao` | `POST/PUT /api/toledo/veiculos` |
| `FN_TOLEDO_CONSULTA_VEICULO` | `@Placa, @Codigo` | `GET /api/toledo/veiculos` |

---

## 10. Queries úteis

Consultas por fluxo estão nos documentos de cada API:

- Contrapartes: [COUNTERPARTIES_API.md](../COUNTERPARTIES_API.md#queries-úteis)
- Tickets: [TICKETS_API.md](../TICKETS_API.md#queries-úteis)
- Functional ACK: [FUNCTIONAL_ACK.md](../FUNCTIONAL_ACK.md#auditoria-tb_functional_ack_log)
- Toledo: [toledo-integration.md](../toledo-integration.md#9-consultas-úteis) e [toledo-weighing-confirmation-fluxo-interno.md](../toledo-weighing-confirmation-fluxo-interno.md#10-consultas-úteis)

---

## 11. Observações

- **Sem transação entre tabelas** nos fluxos Toledo: cada repositório abre a própria conexão, e o que foi gravado antes de uma falha permanece. Contrapartes e produtos gravam pai e filhas na mesma transação.
- **Fusos horários misturados**: tabelas da API em UTC (`SYSUTCDATETIME()`); `TB_UPLOADS.DATA_UPLOAD` em hora local; `DATA` de OCR e pesagem com a hora do Guardian.
- **Tabelas legadas** (`TB_TICKET_INTERFACE`, `TB_TICKET_RETURN_OUTBOX`, `TB_FUNCTIONAL_ACK_OUTBOX`) podem ser arquivadas quando o histórico não for mais necessário.

### Como contribuir

1. Crie ou altere o script em `scripts/sqlserver/` no repositório da aplicação (numeração sequencial, idempotente).
2. Atualize este documento e o mapa de tabelas da seção 1.

---

**Última atualização**: dezembro de 2026

---

↑ [Voltar à documentação](../index.md)
