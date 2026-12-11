# Integração Toledo Guardian

## 1. Visão geral

A API expõe endpoints REST que encapsulam o webservice SOAP da Toledo Guardian (`WS_GUARDIAN_PLUS.asmx`). Os consumidores trabalham com JSON e a API cuida do envelope SOAP, do `SOAPAction`, do parse do XML e do tratamento de erro.

Há dois estilos de endpoint:

- **Dirigidos pelo banco**: recebem só um identificador (`idRegistro` ou placas), leem os dados numa function do REDEXV2, montam o XML e gravam log da chamada. São os usados pela operação.
- **Repasse direto**: recebem o payload em JSON e o repassam ao Guardian, sem log em tabela.

A confirmação de pesagem enviada pela Toledo para a API está em documentos próprios: [contrato](toledo-weighing-confirmation.md) e [fluxo interno](toledo-weighing-confirmation-fluxo-interno.md).

### Arquitetura

`Controller → UseCase → (Repositório SQL) → IToledoGuardianClient`

| Client | Quando |
|--------|--------|
| `ToledoGuardianSoapClient` | `ToledoGuardian:Mode = Real` (todos os ambientes versionados) |
| `ToledoGuardianSandboxClient` | `ToledoGuardian:Mode = Sandbox`: simula o Guardian em memória, sem chamada externa |

---

## 2. Endpoints

> Base route: `/api/toledo`. Todos exigem JWT com a policy `TicketWrite` (scope `ticket.write`), exceto o sandbox (qualquer token válido). Ver [AUTH.md](AUTH.md).

| Método | Rota | Método Guardian | Estilo | Log |
|--------|------|-----------------|--------|-----|
| `POST` | `/tickets` | `CadastraTicketGuardian` | Banco: `FN_TOLEDO_CadastraTicketGuardian` (+ `_cntr`) | `TB_TOLEDO_TICKET_LOG` |
| `POST` | `/tickets/troca-fluxo` | `TrocaFluxoTicket` | Banco: `FN_TOLEDO_TROCA_FLUXO` | `TB_TOLEDO_TICKET_LOG` |
| `PUT` | `/tickets/{ticketNumber}` | `AlteraTicketGuardian` | Repasse | — |
| `GET` | `/tickets/{ticketNumber}/data` | `ExportaTicketParametro` | Repasse | — |
| `GET` | `/tickets/export` | `ExportaTicketParametro` | Repasse | — |
| `POST` | `/tickets/maintenance` | `ManutencaoTicketGuardian` | Repasse | — |
| `POST` | `/tickets/release` | `LiberarTicket` | Repasse | — |
| `POST` | `/display/message` | `EnviaMensagemDisplay` | Repasse | — |
| `POST` | `/barrier/trigger` | `AcionaCancela` | Repasse | — |
| `POST` | `/labels/print` | `ImprimeEtiqueta` | Repasse | — |
| `GET` | `/veiculos` | `ConsultaVeiculoGuardian` | Banco: `FN_TOLEDO_CONSULTA_VEICULO` | `TB_TOLEDO_VEICULO_LOG` |
| `POST` | `/veiculos` | `CadastraVeiculoGuardian` | Banco: `FN_TOLEDO_CAD_VEICULO` (ação `C`) | `TB_TOLEDO_VEICULO_LOG` |
| `PUT` | `/veiculos` | `AlteraVeiculoGuardian` | Banco: `FN_TOLEDO_CAD_VEICULO` (ação `A`) | `TB_TOLEDO_VEICULO_LOG` |
| `POST` | `/weighing-confirmation` e `/weighing-confirmation/v2` | `ExportaTicketParametro` | Ver documento próprio | `TB_TOLEDO_TICKET_LOG` e outras |
| `*` | `/sandbox/*` | — | Apenas sandbox | — |

---

## 3. Formato de resposta

Todos os endpoints `/api/toledo` devolvem o envelope `ServiceResult`:

```json
{
  "success": true,
  "status": "Success",
  "data": { ... },
  "errorCode": null,
  "errorMessage": null,
  "validationErrors": null,
  "warnings": [],
  "traceId": "0HN7..."
}
```

| `status` | HTTP | Quando |
|----------|------|--------|
| `Success` | `200` (ou `202` nos endpoints dirigidos pelo banco, ver abaixo) | Operação aceita |
| `ValidationError` | `400` | Request inválido |
| `NotFound` | `404` | Ticket não encontrado (`/tickets/{n}/data`) |
| `BusinessError` | `422` | Guardian devolveu erro de negócio, ou a function do banco não retornou dados |
| `TechnicalError` | `502` | Timeout, erro de rede, SOAP Fault, XML inválido ou exceção inesperada |

Nos endpoints de repasse, `success = false` vindo do Guardian vira `422` (com o código da Toledo em `errorCode`) ou `502` quando o erro é técnico (`errorCode` `HTTP_TIMEOUT`, `NETWORK_ERROR`, `SOAP_FAULT`, `INVALID_XML` ou `TOLEDO_TECHNICAL_ERROR`).

> **Atenção nos endpoints dirigidos pelo banco** (`POST /tickets`, `/tickets/troca-fluxo`, `GET/POST/PUT /veiculos`): quando o Guardian recusa a operação, a API **não** retorna erro HTTP. Responde `202` (ou `200` na consulta de veículo) com `data.status = "Failed"`. O detalhe fica no log (`ErrorCode`, `ErrorMessage`, `RetornoToledo`). Verifique sempre `data.status`.

---

## 4. Endpoints dirigidos pelo banco

### 4.1 Cadastrar ticket — `POST /api/toledo/tickets`

```json
{ "idRegistro": 12345 }
```

1. `idRegistro <= 0` → `400`.
2. Lê `dbo.FN_TOLEDO_CadastraTicketGuardian(@IdRegistro)`. Sem linha → `422`.
3. Lê os contêineres em `dbo.FN_TOLEDO_CadastraTicketGuardian_cntr(@IdRegistro)`.
4. Grava `TB_TOLEDO_TICKET_LOG` (`TipoRequisicao = CadastraTicketGuardian`, `Status = Pending`).
5. Monta o XML e chama `CadastraTicketGuardian`.
6. Atualiza o log: `Sent` ou `Failed`, com `XmlEnviado`, `RetornoToledo`, `ErrorCode` e `ErrorMessage`.

Resposta `202`:

```json
{ "success": true, "status": "Success", "data": { "idRegistro": 12345, "logId": 987, "status": "Sent" }, "traceId": "..." }
```

No banco, o trigger `TR_NUMTICKET_TOLEDO` em `TB_TOLEDO_TICKET_LOG` (fora deste repositório) grava `TB_REGISTRO.TICKET_TOLEDO` quando `TipoRequisicao = 'CadastraTicketGuardian'`.

### 4.2 Trocar fluxo — `POST /api/toledo/tickets/troca-fluxo`

```json
{ "idRegistro": 12345 }
```

1. Lê `dbo.FN_TOLEDO_TROCA_FLUXO(@IdRegistro)`. Sem linha → `422`; `FluxoCodigo` vazio → `400`.
2. Log `TipoRequisicao = TrocaFluxoTicket` e chamada ao Guardian.

Resposta `200`:

```json
{
  "data": {
    "idRegistro": 12345,
    "logId": 988,
    "status": "Sent",
    "ticketCodigo": "0000095",
    "ticketPlaca": "CRY8819",
    "ticketTag": "",
    "fluxoCodigo": "F2",
    "toledoResult": true
  }
}
```

### 4.3 Veículos — `GET/POST/PUT /api/toledo/veiculos`

**Consulta**: `GET /api/toledo/veiculos?placaVeiculo=CRY8819&codigo=`

- Informe `placaVeiculo` e/ou `codigo` (máx. 8 caracteres cada).
- Lê `dbo.FN_TOLEDO_CONSULTA_VEICULO(@Placa, @Codigo)`, grava `TB_TOLEDO_VEICULO_LOG` (`ConsultaVeiculoGuardian`) e chama o Guardian.
- `data` traz `placaVeiculo`, `codigo`, `logId`, `status` e a lista `veiculos` retornada pelo Guardian.

**Cadastro** (`POST`) e **alteração** (`PUT`):

```json
{ "placaVeiculo": "CRY8819", "placaCarreta": "BIW4F49" }
```

- `placaVeiculo` obrigatória; placas com no máximo 8 caracteres.
- Lê `dbo.FN_TOLEDO_CAD_VEICULO(@Placa, @Carreta, @Acao)` com `@Acao = 'C'` (cadastro) ou `'A'` (alteração).
- Grava `TB_TOLEDO_VEICULO_LOG` (`CadastraVeiculoGuardian` / `AlteraVeiculoGuardian`) e chama o Guardian.
- Resposta `202` com `data = { placaVeiculo, placaCarreta, logId, status, veiculo }`.

---

## 5. Endpoints de repasse

### 5.1 Alterar ticket — `PUT /api/toledo/tickets/{ticketNumber}`

Formato principal (estrutura do Guardian):

```json
{
  "dadosTicket": {
    "codigo": "0000095",
    "veiculo": { "placaVeiculo": "CRY8819", "placaCarreta": "BIW4F49" },
    "tagAssociado": "TAG-001",
    "observacao": "Ajuste de cadastro",
    "referenciaIntegracao": "MICROLED-123",
    "conteineres": [ { "codigo": "C1", "conteiner": "MSCU1234567", "descricao": "Container" } ],
    "pontosDoFluxo": [ { "ponto": "P2", "estacaoControle": "EST02" } ]
  },
  "cfgAlteracao": {
    "ignoraTransportadora": false, "ignoraEmissor": false, "ignoraItens": false,
    "ignoraMotorista": false, "ignoraDocumentos": false, "ignoraCamposAdicionais": false,
    "ignoraFatorCorrecao": false, "ignoraConteineres": false, "ignoraFluxo": false,
    "ignoraCarretasSecundarias": false
  }
}
```

`dadosTicket` aceita também motorista, transportadora, emissor, itens, documentos, campos adicionais, carretas secundárias, embalagens, fatores de correção, configuração de fila, pesagem inicial e os campos numéricos de peso (`pesoAlvo`, `tara`, `pesoBruto` etc.).

Para compatibilidade, o request ainda aceita campos planos legados: `flowCode`, `mainPlate`, `trailerPlate`, `trailerPlate2`, `tagCode`, `containerNumber`, `operationType`, `driverName`, `driverDocument`, `notes`.

### 5.2 Dados do ticket — `GET /api/toledo/tickets/{ticketNumber}/data`

Consulta o ticket pelo código usando `ExportaTicketParametro`. Ticket inexistente → `404`. Falha técnica → `502`.

### 5.3 Exportar ticket — `GET /api/toledo/tickets/export`

```http
GET /api/toledo/tickets/export?ticketCodigo=0000095
GET /api/toledo/tickets/export?ticketPlaca=CRY8819
GET /api/toledo/tickets/export?ticketTag=TAG-001
```

Informe ao menos um parâmetro. `data.tickets[]` traz o ticket completo: cabeçalho, transportadora, emissor, documentos, `operacoes`, `integracoesOcr`, `errosOperacoesTicket`, contêineres, carretas secundárias, campos adicionais e períodos. O Guardian considera sucesso `Erro = 0` ou `303221`.

### 5.4 Manutenção — `POST /api/toledo/tickets/maintenance`

```json
{
  "dados": { "ticketCodigo": "0000095", "numOperacao": 10 },
  "configuracao": { "reabrirSemVaga": false }
}
```

Identifique o ticket por `ticketCodigo`, `ticketPlaca` ou `ticketTag`. `numOperacao > 0`.

### 5.5 Liberar ticket (OCR NOK) — `POST /api/toledo/tickets/release`

```json
{
  "dados": {
    "codigoTicket": "0000095",
    "listaJustificativa": [
      {
        "codigoErroOperacao": "<GUID do erro>",
        "motivoErro": 306833,
        "observacaoErro": "Placa suja",
        "corrigeCadastro": "NAO",
        "valorAlteracao": ""
      }
    ]
  }
}
```

- Ao menos uma justificativa.
- `corrigeCadastro`: `NAO`, `ALTERAR`, `INCLUIR` ou `EXCLUIR`.
- Os erros pendentes do ticket ficam em `TB_TOLEDO_ERROS_EXPORTA_TICKET` (gravados pela confirmação de pesagem).

### 5.6 Mensagem no display — `POST /api/toledo/display/message`

```json
{ "pontoControle": "PC01", "posicao": 1, "mensagem": "DIRIJA-SE A BALANCA", "tempo": 10 }
```

`pontoControle` obrigatório, `posicao` em `0|1|2`, `tempo >= 0`. Resposta com `commandId` e `isQueued`.

### 5.7 Acionar cancela — `POST /api/toledo/barrier/trigger`

```json
{ "pontoControle": "PC01", "lado": "A", "comando": "A" }
```

`lado`: `A`, `B`, `E`, `S` ou `T`. `comando`: `A` (abrir) ou `F` (fechar).

### 5.8 Imprimir etiqueta — `POST /api/toledo/labels/print`

Com ticket:

```json
{
  "dados": {
    "codigoPontoDeControle": "PC01",
    "codigoPeriferico": "IMP01",
    "codigoEtiqueta": "ETQ_PADRAO",
    "ticketCodigo": "0000095"
  }
}
```

Avulsa (script ZPL):

```json
{
  "dados": {
    "codigoPontoDeControle": "PC01",
    "codigoPeriferico": "IMP01",
    "scriptEtiqueta": "^XA^FO50,50^ADN,36,20^FDTESTE^FS^XZ"
  }
}
```

`codigoPontoDeControle` e `codigoPeriferico` obrigatórios. Sem `scriptEtiqueta`, exige `codigoEtiqueta` e um identificador de ticket.

---

## 6. Fluxos de operação

### Entrada normal (OCR OK)

1. `POST /tickets` com o `idRegistro` (cadastro no Guardian).
2. Pesagem na balança → Toledo chama `POST /weighing-confirmation`.
3. Se necessário: `POST /tickets/troca-fluxo`, `POST /display/message`, `POST /barrier/trigger`, `POST /labels/print`.

### OCR NOK (aguardando liberação)

1. A confirmação de pesagem grava os erros em `TB_TOLEDO_ERROS_EXPORTA_TICKET`.
2. `POST /tickets/release` com as justificativas.
3. `GET /tickets/export` para confirmar o novo estado.
4. Segue o fluxo normal.

---

## 7. Sandbox

Disponível só quando **`ASPNETCORE_ENVIRONMENT = Development` e `ToledoGuardian:Mode = Sandbox`**; fora disso responde `404`.

| Método | Rota | Descrição |
|--------|------|-----------|
| `POST` | `/api/toledo/sandbox/reset` | Limpa e recria os cenários simulados |
| `GET` | `/api/toledo/sandbox/tickets` | Lista tickets simulados |
| `GET` | `/api/toledo/sandbox/tickets/{codigo}` | Ticket simulado por código |
| `GET` | `/api/toledo/sandbox/commands` | Comandos recebidos (display, cancela etc.) |

---

## 8. Configuração

| Chave | Uso |
|-------|-----|
| `ToledoGuardian:Mode` | `Real` ou `Sandbox` |
| `ToledoGuardian:BaseUrl` | Endpoint SOAP (`.../WS_GUARDIAN_PLUS.asmx`). Em HML aponta para o ambiente `-val` |
| `ToledoGuardian:SoapNamespace` | `http://toledobrasil.com.br/WS_Guardian` |
| `ToledoGuardian:*SoapAction` | Um `SOAPAction` por método (`CreateTicket`, `UpdateTicket`, `ExportTicket`, `MaintainTicket`, `SendDisplayMessage`, `TriggerBarrier`, `ReleaseTicket`, `PrintLabel`, `CadastraVeiculo`, `AlteraVeiculo`, `ConsultaVeiculo`, `TrocaFluxoTicket`) |
| `ToledoGuardian:DefaultProduto` / `DefaultCodigo` | Campos `produto` / `codigo` do envelope (`WS G` / `01`) |
| `ToledoGuardian:TimeoutSeconds` | Timeout das chamadas SOAP (30) |

---

## 9. Consultas úteis

```sql
-- Log das chamadas de ticket (cadastro, troca de fluxo, exportação da pesagem)
SELECT TOP 50 Id, IdRegistro, TipoRequisicao, Status, ErrorCode, ErrorMessage, CreatedAt, UpdatedAt
FROM dbo.TB_TOLEDO_TICKET_LOG
ORDER BY Id DESC;

-- Chamadas de um registro
SELECT * FROM dbo.TB_TOLEDO_TICKET_LOG
WHERE IdRegistro = 12345 AND TipoRequisicao IN ('CadastraTicketGuardian', 'TrocaFluxoTicket')
ORDER BY Id DESC;

-- Log de veículos
SELECT TOP 50 Id, PlacaVeiculo, PlacaCarreta, Codigo, Acao, TipoRequisicao, Status, ErrorCode, ErrorMessage, CreatedAt
FROM dbo.TB_TOLEDO_VEICULO_LOG
ORDER BY Id DESC;
```

> `TB_TOLEDO_TICKET_LOG.IdRegistro` tem significado diferente conforme `TipoRequisicao`: no cadastro e na troca de fluxo é o id do registro de origem; em `ExportaTicketParametro` é o `AUTONUM` de `TB_TOLEDO_PESAGEM_CONFIRMACAO`. Filtre sempre por `TipoRequisicao`.

---

↑ [Voltar à documentação](index.md)
