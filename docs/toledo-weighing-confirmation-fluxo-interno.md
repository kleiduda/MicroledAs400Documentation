# Confirmação de Pesagem (Toledo) — Fluxo interno

Documento técnico do que acontece dentro da API Microled.As400 quando a Toledo chama o endpoint `weighing-confirmation`. O contrato voltado ao consumidor (Toledo) está em [toledo-weighing-confirmation.md](toledo-weighing-confirmation.md).

Estado do código analisado: branch `develop`, commit `f3ad02b` ("cenario conteiner no teste de integracao weighing-confirmation").

---

## 1. Resumo

1. A Toledo envia `plate`, `weight` e `ticket`.
2. A API grava o payload em `TB_TOLEDO_PESAGEM_CONFIRMACAO`.
3. A API chama o método SOAP `ExportaTicketParametro` do Guardian passando **apenas o código do ticket** e grava XML enviado e retorno em `TB_TOLEDO_TICKET_LOG`.
4. Com o ticket exportado (somente o primeiro da lista), a API grava:
   - erros de operação em `TB_TOLEDO_ERROS_EXPORTA_TICKET`;
   - imagens OCR **da operação atual** no FileManager (disco + `TB_FILES`) e o registro em `TB_UPLOADS`, como entrada (50) ou saída (51) conforme o tipo da operação;
   - uma linha por integração OCR **da operação atual** em `TB_TOLEDO_OCR`;
   - uma linha de pesagem em `TB_TOLEDO_PESAGEM`.

"Operação atual" é a última `OperacaoTicket` que não é pré-cadastro, ou seja, a pesagem que gerou a chamada.

> **Sobre functions do banco:** este fluxo **não executa nenhuma function SQL**. O enriquecimento dos dados vem inteiramente do retorno do `ExportaTicketParametro`. As functions `FN_TOLEDO_CadastraTicketGuardian`, `FN_TOLEDO_CadastraTicketGuardian_cntr` e `FN_TOLEDO_TROCA_FLUXO` pertencem aos fluxos de cadastro de ticket (`RegisterTicketGuardianUseCase`) e troca de fluxo (`TrocaFluxoTicketUseCase`).
>
> O commit `3d3f879` trocou o `INSERT ... OUTPUT` por `OUTPUT ... INTO @tabela` em `TB_TOLEDO_PESAGEM_CONFIRMACAO` e `TB_TOLEDO_TICKET_LOG` "para trabalhar em conjunto com trigger". No banco de testes só existe o trigger `TR_NUMTICKET_TOLEDO` em `TB_TOLEDO_TICKET_LOG`, que age apenas quando `TipoRequisicao = 'CadastraTicketGuardian'` (grava `TB_REGISTRO.TICKET_TOLEDO`). Ele não afeta este fluxo, mas é ele que alimenta `TB_REGISTRO.TICKET_TOLEDO`, campo usado pela view `VW_TOLEDO_FOTOS_OCR` para ligar as fotos gravadas aqui ao registro (ver seção 9). O trigger **não está versionado** neste repositório.

---

## 2. Endpoints

| Rota | Controller | Autenticação |
|------|------------|--------------|
| `POST /api/toledo/weighing-confirmation` | `WeighingConfirmationController` | JWT, policy `TicketWrite` |
| `POST /api/toledo/weighing-confirmation/v2` | `WeighingConfirmationV2Controller` | `[AllowAnonymous]` (sem autenticação) |

As duas rotas chamam o mesmo `IWeighingConfirmationUseCase` e têm o mesmo comportamento.

Request (`WeighingConfirmationRequest`):

```json
{ "plate": "CRY8819", "weight": 18830, "ticket": "0000095" }
```

---

## 3. Camadas e arquivos

| Camada | Arquivo | Responsabilidade |
|--------|---------|------------------|
| API | `src/Microled.As400.Api/Controllers/WeighingConfirmationController.cs` e `WeighingConfirmationV2Controller.cs` | Recebe o POST e converte `ServiceResult` em HTTP status |
| Use case | `src/Microled.As400.Business/UseCases/Toledo/WeighingConfirmationUseCase.cs` | Valida body nulo, converte exceções em `ServiceResult` |
| Serviço | `src/Microled.As400.Business/Services/WeighingConfirmationService.cs` | Orquestra todo o fluxo |
| Serviço | `src/Microled.As400.Business/Services/ToledoExportaTicketErroService.cs` | Grava erros do ExportaTicket |
| Serviço | `src/Microled.As400.Business/Services/ToledoOcrImageMigrationService.cs` | Baixa imagens OCR, grava `TB_UPLOADS`, envia ao FileManager |
| Serviço | `src/Microled.As400.Business/Services/FileManagerService.cs` | Valida e salva arquivo em disco, grava `TB_FILES` |
| Client SOAP | `src/Microled.As400.Infrastructure/Clients/ToledoGuardianClient.cs` (via `ToledoGuardianSoapClient`) | Monta envelope, chama Guardian, faz parse do XML |
| Client HTTP | `src/Microled.As400.Infrastructure/Clients/ToledoOcrImageHttpClient.cs` | Busca imagem OCR em Base64 (Envia_Photo) |
| Repositórios | `src/Microled.As400.Infrastructure/Repositories/SqlServer*Repository.cs` | INSERT/UPDATE via Dapper, uma conexão por chamada |

Em `ToledoGuardian:Mode = Sandbox` o client registrado é `ToledoGuardianSandboxClient`, que não chama a Toledo. Todos os `appsettings` versionados usam `Real`.

---

## 4. Diagrama de sequência

```mermaid
sequenceDiagram
    autonumber
    participant T as Toledo
    participant API as Controller + UseCase
    participant S as WeighingConfirmationService
    participant DB as SQL Server (REDEXV2)
    participant G as Guardian SOAP
    participant IMG as Envia_Photo (imagem OCR)
    participant FM as FileManager (disco)

    T->>API: POST weighing-confirmation {plate, weight, ticket}
    API->>S: ProcessAsync
    S->>S: NormalizeAndValidate
    S->>DB: INSERT TB_TOLEDO_PESAGEM_CONFIRMACAO (retorna AUTONUM)
    S->>DB: INSERT TB_TOLEDO_TICKET_LOG (Pending)
    S->>G: ExportaTicketParametro(produto, codigo, ticketCodigo)
    G-->>S: XML do ticket
    S->>DB: UPDATE TB_TOLEDO_TICKET_LOG (Success/Error, XmlEnviado, RetornoToledo)
    alt sem sucesso ou sem tickets
        S-->>API: 200 "Toledo export returned no tickets."
    else ticket retornado
        S->>DB: INSERT TB_TOLEDO_ERROS_EXPORTA_TICKET (se não existir TICKET_CODIGO+GUID_ERRO)
        S->>S: seleciona IntegracaoOCR da operação atual e define entrada/saída
        loop cada IntegracaoOCR da operação atual com Fonte
            S->>IMG: GET image?CaminhoCompletoDaFoto=...
            IMG-->>S: imagemBase64
            S->>DB: INSERT TB_UPLOADS (DIRETORIO e JSON_RETORNO vazios)
            S->>FM: UploadAsync (até 3 tentativas)
            FM->>DB: INSERT TB_FILES
            S->>DB: UPDATE TB_UPLOADS (DIRETORIO, JSON_RETORNO)
        end
        loop cada IntegracaoOCR da operação atual
            S->>DB: INSERT TB_TOLEDO_OCR
        end
        S->>DB: INSERT TB_TOLEDO_PESAGEM (1 linha)
        S-->>API: 200 "Weighing confirmation processed successfully."
    end
    API-->>T: ServiceResult
```

---

## 5. Passo a passo

### 5.1 Validação e normalização

`WeighingConfirmationService.NormalizeAndValidate` (linha ~422):

- `plate`: `Trim()` e `ToUpperInvariant()`. Vazio gera `ArgumentException("Plate is required.")`.
- `ticket`: `Trim()`. Vazio gera `ArgumentException("Ticket is required.")`.
- `weight`: precisa ser `> 0`, senão `ArgumentException("Weight must be greater than zero.")`.

Body nulo é tratado antes, no use case. Todas essas situações retornam HTTP 400 e **nada é gravado**.

### 5.2 Gravação do payload recebido

`SaveIncomingPayloadAsync` (linha ~120) → `SqlServerWeighingConfirmationLogRepository`.

```sql
INSERT INTO dbo.TB_TOLEDO_PESAGEM_CONFIRMACAO (PLATE, WEIGHT, TICKET, DATA_RECEBIMENTO)
OUTPUT INSERTED.AUTONUM INTO @InsertedIds
VALUES (@Plate, @Weight, @Ticket, @ReceivedAt);
```

| Coluna | Valor |
|--------|-------|
| `PLATE` | placa normalizada |
| `WEIGHT` | peso recebido |
| `TICKET` | código do ticket recebido |
| `DATA_RECEBIMENTO` | `DateTime.UtcNow` (UTC) |

O `AUTONUM` retornado (chamado de `logId`) é usado como `IdRegistro` no log do passo seguinte.

### 5.3 Chamada ao ExportaTicketParametro

`CallExportTicketAsync` (linha ~148).

1. `INSERT` em `TB_TOLEDO_TICKET_LOG` com `IdRegistro = (int)logId`, `TipoRequisicao = 'ExportaTicketParametro'`, `Status = 'Pending'`.
2. `ToledoGuardianClient.ExportTicketsAsync` monta o envelope (`BuildExportTicketSoapEnvelope`, linha ~2042):

   ```xml
   <soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
     <soap:Body>
       <ExportaTicketParametro xmlns="http://toledobrasil.com.br/WS_Guardian">
         <produto>WS G</produto>
         <codigo>01</codigo>
         <ticketCodigo>0000095</ticketCodigo>
       </ExportaTicketParametro>
     </soap:Body>
   </soap:Envelope>
   ```

   `produto` e `codigo` vêm de `ToledoGuardian:DefaultProduto` e `ToledoGuardian:DefaultCodigo`. **Placa e peso recebidos não são enviados à Toledo.**

3. POST para `ToledoGuardian:BaseUrl` com header `SOAPAction` = `ToledoGuardian:ExportTicketSoapAction`, timeout `ToledoGuardian:TimeoutSeconds` (30 s).
4. Parse (`ParseExportTicketResponse`, linha ~2211):
   - SOAP Fault → `Success=false`, `ErrorCode=-1`.
   - Lê `Erro` e `ErroMSG` do `ExportaTicketParametroResult` (ou do `Response`).
   - Sucesso quando `Erro` é `0` ou `303221`. Se não vier `Erro`, sucesso = existir pelo menos um `<Ticket>`.
   - Timeout, erro de rede, HTTP não 2xx e XML inválido são capturados no client e viram `Success=false`, `ErrorCode=-1`, sem exceção.
5. `UPDATE` em `TB_TOLEDO_TICKET_LOG`:

| Coluna | Valor |
|--------|-------|
| `Status` | `Success` ou `Error` (ou `Exception`, ver abaixo) |
| `XmlEnviado` | envelope SOAP enviado |
| `RetornoToledo` | `JsonSerializer.Serialize(ExportGuardianTicketResponse)`. É o formato do arquivo `JsonCompleto.json` |
| `ErrorCode` | `ErrorCode` como texto (`0`, `303221`, `-1`...) |
| `ErrorMessage` | `ErroMSG` da Toledo ou mensagem técnica |
| `UpdatedAt` | `SYSUTCDATETIME()` |

`Status = 'Exception'` só ocorre se algo dentro do `try` lançar exceção (na prática, falha no próprio `UPDATE`), já que o client não propaga erros de comunicação. Nesse caso a exceção sobe e a API responde 502.

**Se `Success = false` ou não houver tickets**, o fluxo para aqui e responde **HTTP 200** com `data.message = "Weighing confirmation received. Toledo export returned no tickets."`.

### 5.4 Campos do XML usados pelo fluxo

O fluxo usa **somente `Tickets[0]`** para OCR, uploads e pesagem. Os erros (passo 5.5) são gravados para todos os tickets retornados.

| DTO | Origem no XML | Observação |
|-----|---------------|------------|
| `Ticket.Sequencial` | `Ticket/Sequencial` | vira `ticketId` em todas as tabelas (`?? 0`) |
| `Ticket.Codigo` | `Ticket/Codigo` | |
| `Ticket.PlacaCarreta` | `Ticket/PlacaCarreta` | |
| `Ticket.DataPesagem` | `Ticket/DataPesagem` | |
| `Ticket.TipoOperacao` | `Ticket/TipoOperacao` | define entrada/saída das imagens |
| `Operacao.Sequencial`, `PontoDeControle`, `TipoOperacaoCodigo`, `Peso` | filhos diretos de cada `OperacaoTicket` | `ParseOperacoes`, linha ~2595 |
| `IntegracaoOcr.Placa` | `PlacaOCR` ou `Placa` | `ParseIntegracoesOcr`, linha ~2645 |
| `IntegracaoOcr.Fonte` | `CaminhoCompletoDaFoto` ou `Fonte` | caminho da imagem no servidor Toledo |
| `IntegracaoOcr.TipoDaPlaca`, `SequencialOperacaoTicket`, `Conteiner`, `DataLeitura` (`Data`), `PontoDeControle` | filhos de `IntegracaoOCR` | |
| `ErroOperacao.*` | itens `ErrosOperacoesTicket` com `TipoErro`, `CodigoErroOperacao` ou `Codigo` | `ParseErrosOperacoesTicket`, linha ~2619 |

### 5.5 TB_TOLEDO_ERROS_EXPORTA_TICKET

`ToledoExportaTicketErroService.SaveFromExportedTicketsAsync` → `SqlServerToledoExportaTicketErroRepository`. Uma linha por item de `ErrosOperacoesTicket`, de todos os tickets.

```sql
IF NOT EXISTS (SELECT 1 FROM dbo.TB_TOLEDO_ERROS_EXPORTA_TICKET
               WHERE TICKET_CODIGO = @TicketCodigo AND GUID_ERRO = @GuidErro)
INSERT INTO dbo.TB_TOLEDO_ERROS_EXPORTA_TICKET (...) VALUES (...)
```

Violação de unique key (erros 2601/2627, `UK_ERROR_EXPORTA_TICKET`) também é ignorada. **É a única tabela do fluxo com proteção contra duplicidade.**

| Coluna | Origem |
|--------|--------|
| `TICKETID` | `Ticket.Sequencial` |
| `TICKET_CODIGO` | `Ticket.Codigo` |
| `TIPO_ERRO` | `TipoErro` |
| `CODIGO_ERRO` | `CodigoErroOperacao` |
| `GUID_ERRO` | `Codigo` do erro (GUID) |
| `OBSERVACAO` | `Observacao` |
| `MOTIVO` | `MotivoErroOperacao` |
| `CODIGOOPERACAO` | `TipoOperacaoCodigo` da operação com `Sequencial = OperacoesTicketSequencial`. Sem correspondência: última operação que não seja pré-cadastro |
| `PLACAOCR` | placa das integrações OCR com o mesmo `SequencialOperacaoTicket`, preferindo `TipoDaPlaca = 303713`. Sem correspondência: mesma regra sobre todas as integrações OCR |
| `DATA_GRAVACAO` | `DateTime.UtcNow` (UTC) |

Uma exceção aqui (ex.: banco fora) **interrompe o fluxo** e a API responde 502.

### 5.6 Imagens OCR: TB_UPLOADS, FileManager e TB_FILES

`ToledoOcrImageMigrationService.MigrateOcrImagesAsync` (linha ~49).

**Quais imagens** (`WeighingConfirmationService.SelectIntegracoesOcrDaOperacao`): só as `IntegracaoOCR` com `SequencialOperacaoTicket` igual ao `Sequencial` da operação atual. As imagens de pesagens anteriores já foram gravadas na chamada correspondente e não são repetidas. Integrações sem `SequencialOperacaoTicket` são ignoradas (com warning). Se o ticket não tiver operação de pesagem, nenhuma imagem é gravada.

**Entrada ou saída** (`WeighingConfirmationService.ResolveSentidoOperacao`), pelo `TipoOperacaoCodigo` da operação atual:

| `TipoOperacaoCodigo` | Operação | Sentido | `AUTONUM_TIPO_PROCESSO` |
|----------------------|----------|---------|-------------------------|
| `2` | Pesagem Inicial | `E` | 50 (`GATE_ENT`, ENTRADA GATE OCR) |
| `3` | Pesagem Final | `S` | 51 (`GATE_SAI`, SAIDA GATE OCR) |
| outro | — | `E` (com warning) | 50 |

Antes deste ajuste o sentido vinha de `Ticket.TipoOperacao == 2`, campo que a Toledo devolve nulo, e todas as imagens eram gravadas como entrada.

**Etapa de processo** por tipo de placa (`EtapaMap`, linha ~13), conferida contra `dbo.TB_ETAPA_PROCESSO`:

| `TipoDaPlaca` | Descrição no catálogo | Etapa entrada (tipo 50) | Etapa saída (tipo 51) |
|---------------|-----------------------|-------------------------|-----------------------|
| 303712 | FOTO PLACA CARRETA | 29 | 33 |
| 303713 | FOTO PLACA CAVALO | 28 | 32 |
| 306772 | FOTO CONTEINER | 30 | 34 |
| 312818 | FOTO PLACA REBOQUE | 31 | 35 |

`TipoDaPlaca` ausente ou `<= 0`: se a integração tiver `Conteiner`, assume 306772; senão 303713.

**Para cada `IntegracaoOCR`** (`MigrateOcrItemAsync`, linha ~91):

1. `Fonte` vazia → ignora (sem `TB_UPLOADS`).
2. `TipoDaPlaca` sem etapa mapeada → ignora.
3. `GET {ExternalServices:ToledoOcrImage:BaseUrl}/image?CaminhoCompletoDaFoto={Fonte}`. Espera `{ "sucesso": true, "imagemBase64": "...", "mensagem": "..." }`. Falha ou Base64 vazio → ignora (sem `TB_UPLOADS`).
4. `INSERT` em `TB_UPLOADS`:

   | Coluna | Valor |
   |--------|-------|
   | `AUTONUM_UPLOAD` | `NEXT VALUE FOR dbo.Seq_TB_uploads` |
   | `AUTONUM_REFERENCIA` | `Ticket.Sequencial` (id do ticket no Guardian) |
   | `AUTONUM_TIPO_PROCESSO` | 50 ou 51 |
   | `AUTONUM_ETAPA_PROCESSO` | etapa da tabela acima |
   | `AUTONUM_TIPO_DOCUMENTO` | `0` |
   | `DATA_UPLOAD` | `GETDATE()` (hora local do SQL Server) |
   | `ARQUIVO` | nome do arquivo extraído de `Fonte` (ex.: `##########_CC_000002_BIW4F49.JPG`) |
   | `EXTENSAO` | extensão em maiúsculas (ex.: `JPG`) |
   | `DIRETORIO` | `''` |
   | `JSON_RETORNO` | `''` |
   | `FLAG_ATIVO` | `1` |

5. Upload no FileManager (chamada em processo, não HTTP):
   - Path relativo: `UPLOADS/TOLEDO_OCR/TCK_{ticket recebido}`.
   - Arquivo físico: `{FileStorage:BaseStoragePath}/UPLOADS/TOLEDO_OCR/TCK_{ticket}/{arquivo}`.
   - `FileType` sempre `JPEG`.
   - Grava uma linha em `TB_FILES` (Id, FileName, RelativePath, StoredPath, SizeInBytes, Sha256...).
   - Até `ExternalServices:ToledoOcrImage:MaxUploadAttempts` tentativas (padrão 3), com espera de 1 s e 2 s. A 1ª tentativa usa `Overwrite=false`; as seguintes `Overwrite=true`.
6. Upload com sucesso → `UPDATE TB_UPLOADS SET EXTENSAO, DIRETORIO = path relativo, JSON_RETORNO = UploadFileResponse em JSON camelCase`.

   Exemplo de `JSON_RETORNO`:

   ```json
   {"storedPath":"D:/.../UPLOADS/TOLEDO_OCR/TCK_0000095/##########_CV_000002_CRY8819.JPG","fileName":"##########_CV_000002_CRY8819.JPG","fileType":2,"sizeInBytes":123456,"sha256":"...","createdAt":"2026-11-05T19:20:01Z"}
   ```

Qualquer falha em uma imagem (inclusive erro de banco no `TB_UPLOADS`) é registrada como warning e **não interrompe** o ticket. Se o upload esgotar as tentativas, a linha de `TB_UPLOADS` fica com `DIRETORIO` e `JSON_RETORNO` vazios.

### 5.7 TB_TOLEDO_OCR

`SaveOcrEntriesAsync`. Uma linha por `IntegracaoOCR` **da operação atual** (mesma seleção de 5.6), **com ou sem imagem**.

| Coluna | Origem |
|--------|--------|
| `TICKETID` | `Ticket.Sequencial` |
| `SEQUENCIAL` | `Ticket.Sequencial` (mesmo valor de `TICKETID`) |
| `DATA` | `IntegracaoOCR.Data` ou `UtcNow` |
| `PONTODECONTROLE` | `PontoDeControle` da operação com `Sequencial = SequencialOperacaoTicket` (ex.: `B2`). Sem correspondência: ponto da pesagem (5.8). O `PontoDeControle` da própria `IntegracaoOCR` (ex.: `6`) não é usado |
| `PLACAOCR` | valor lido pela câmera, maiúsculo, até 20 caracteres. Leitura de contêiner (`TIPODAPLACA = 306772`): número do contêiner (`<Conteiner>`); se vier em branco, o `<PlacaOCR>` (ex.: `YYY0000` = sem leitura). Demais leituras: `<PlacaOCR>` |
| `PLACACONVERGENTE` | placa OCR (`<PlacaOCR>`) igual à `plate` recebida (sem diferenciar maiúsculas) |
| `CODIGOOPERACAO` | `TipoOperacaoCodigo` da mesma operação. Sem correspondência: código da pesagem (5.8) |
| `TIPODAPLACA` | `TipoDaPlaca` (mesma regra de fallback de 5.6) |
| `SEQUENCIALOPERACAOTICKET` | `SequencialOperacaoTicket` da integração OCR, que é sempre o `Sequencial` da operação atual |

Uma exceção aqui interrompe o fluxo (API responde 502) e `TB_TOLEDO_PESAGEM` não é gravada.

### 5.8 TB_TOLEDO_PESAGEM

`SavePesagemEntryAsync` (linha ~255). **Uma linha por chamada.**

"Pré-cadastro" é toda operação cujo `PontoDeControle` contém `PRE` ou `PRÉ`.

| Coluna | Origem |
|--------|--------|
| `TICKETID` | `Ticket.Sequencial` |
| `SEQUENCIAL` | `Ticket.Sequencial` |
| `DATA` | `Ticket.DataPesagem` ou `UtcNow` |
| `PONTODECONTROLE` | `PontoDeControle` da última operação que não é pré-cadastro |
| `PLACAOCR` | **`plate` recebida da Toledo**, não a placa lida pelo OCR |
| `PLACACONVERGENTE` | `Ticket.PlacaCarreta` igual à `plate` recebida |
| `CODIGOOPERACAO` | `TipoOperacaoCodigo` da última operação que não é pré-cadastro |
| `TIPODAPLACA` | fixo `303713` |
| `SEQUENCIALOPERACAOTICKET` | `Sequencial` da operação atual (ex.: 187 na pesagem inicial, 188 na final), o mesmo gravado nas linhas de `TB_TOLEDO_OCR` dessa pesagem. Sem operação de pesagem: `NULL`. Até o commit `7b16f40` era fixo `1` |
| `PESO` | `Peso` da última operação não pré-cadastro que tenha peso. Sem peso no XML: `weight` recebido |

### 5.9 Resposta

Sucesso (HTTP 200):

```json
{
  "success": true,
  "status": "Success",
  "data": {
    "message": "Weighing confirmation processed successfully.",
    "fileManagerServer": "<hostname do servidor IIS>",
    "fileManagerApiPath": "/api/filemanager/files",
    "fileStorageBasePath": "<FileStorage:BaseStoragePath>",
    "ocrImageApiBaseUrl": "<ExternalServices:ToledoOcrImage:BaseUrl>"
  },
  "warnings": [],
  "traceId": "..."
}
```

| Situação | HTTP | `status` / `errorCode` |
|----------|------|------------------------|
| Processado | 200 | `Success` |
| Export sem sucesso ou sem tickets | 200 | `Success` (mensagem "...returned no tickets.") |
| Body nulo ou campo inválido | 400 | `ValidationError` / `VALIDATION_ERROR` |
| Sem token / token inválido (rota sem `/v2`) | 401 / 403 | |
| Qualquer outra exceção (banco, etc.) | 502 | `TechnicalError` / `UNEXPECTED_ERROR` |

---

## 6. O que fica gravado em cada cenário

| Cenário | PESAGEM_CONFIRMACAO | TICKET_LOG | ERROS | UPLOADS / TB_FILES | OCR | PESAGEM | HTTP |
|---------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Validação falha | não | não | não | não | não | não | 400 |
| Guardian fora / timeout / erro | sim | sim (`Error`, `-1`) | não | não | não | não | 200 |
| Guardian retorna sem ticket | sim | sim | não | não | não | não | 200 |
| Falha ao gravar ERROS | sim | sim | parcial | não | não | não | 502 |
| Imagem OCR indisponível | sim | sim | sim | sem linha para a imagem | sim | sim | 200 |
| Upload FileManager esgota tentativas | sim | sim | sim | linha com `DIRETORIO` vazio | sim | sim | 200 |
| Falha ao gravar OCR | sim | sim | sim | sim | parcial | não | 502 |
| Falha ao gravar PESAGEM | sim | sim | sim | sim | sim | não | 502 |

Não há transação envolvendo as tabelas. Cada repositório abre a própria conexão e o que foi gravado antes de uma falha permanece.

---

## 7. Exemplo com o retorno de `JsonCompleto.json`

Ticket `0000095`, `TipoOperacao = null`, `PlacaCarreta = BIW4F49`. Operações: 186 `PRÉ-CADASTRO`, 187 `B2` (pesagem inicial, peso 7730, código 2), 188 `B3` (pesagem final, peso 18830, código 3). Quatro integrações OCR (carreta e cavalo nas operações 187 e 188) e dois erros.

Na operação real a Toledo chama a API duas vezes, e o `ExportaTicketParametro` devolve o histórico acumulado:

1. Após B2: `{ "plate": "CRY8819", "weight": 7730, "ticket": "0000095" }`. O retorno tem as operações 186 e 187. Operação atual = 187.
2. Após B3: `{ "plate": "CRY8819", "weight": 18830, "ticket": "0000095" }`. O retorno tem as operações 186, 187 e 188. Operação atual = 188.

Resultado após as duas chamadas. É o cenário do teste de integração `WeighingConfirmationSqlServerIntegrationTests`, executado com sucesso no banco de testes:

- `TB_TOLEDO_PESAGEM_CONFIRMACAO` e `TB_TOLEDO_TICKET_LOG`: 2 linhas cada.
- `TB_TOLEDO_ERROS_EXPORTA_TICKET`: 2 linhas. Operação 187 → `CODIGOOPERACAO = 2`; operação 188 → `3`. `PLACAOCR = CRY8819` nas duas. O erro da 187 não é duplicado na 2ª chamada.
- `TB_UPLOADS` (e `TB_FILES`): 4 linhas.

  | Chamada | ARQUIVO | TIPO_PROCESSO | ETAPA_PROCESSO |
  |---------|---------|---------------|----------------|
  | B2 | `##########_CC_000002_BIW4F49.JPG` | 50 | 29 (FOTO PLACA CARRETA) |
  | B2 | `##########_CV_000002_CRY8819.JPG` | 50 | 28 (FOTO PLACA CAVALO) |
  | B3 | `188CARRETA.JPG` | 51 | 33 (FOTO PLACA CARRETA) |
  | B3 | `118CAVALO.JPG` | 51 | 32 (FOTO PLACA CAVALO) |

- `TB_TOLEDO_OCR`: 4 linhas, duas por chamada.

  | PLACAOCR | PONTODECONTROLE | CODIGOOPERACAO | TIPODAPLACA | SEQ. OPERAÇÃO | CONVERGENTE |
  |----------|-----------------|----------------|-------------|---------------|-------------|
  | BIW4F49 | B2 | 2 | 303712 | 187 | 0 |
  | CRY8819 | B2 | 2 | 303713 | 187 | 1 |
  | BIW4F49 | B3 | 3 | 303712 | 188 | 0 |
  | CRY8819 | B3 | 3 | 303713 | 188 | 1 |

- `TB_TOLEDO_PESAGEM`: 2 linhas. B2 / código 2 / 7730 e B3 / código 3 / 18830. `PLACAOCR = CRY8819`, `PLACACONVERGENTE = 0` nas duas (compara com `PlacaCarreta = BIW4F49`).

> O arquivo `JsonCompleto.json` na raiz não é JSON válido no estado atual: tem escape inválido em `"...\188CARRETA.JPG"` (linha 140), vírgula sobrando após o último item de `ErrosOperacoesTicket` e a data `2026-11-55`. As fixtures do teste (`tests/Microled.As400.Tests/Fixtures/Toledo/`) usam os mesmos dados com esses pontos corrigidos.

---

## 8. Configuração usada

| Chave | Uso | Valor padrão / versionado |
|-------|-----|---------------------------|
| `ToledoGuardian:Mode` | `Real` ou `Sandbox` | `Real` |
| `ToledoGuardian:BaseUrl` | endpoint SOAP | Produção: `https://nlt-guardian-cuo-val.ldc.local/WS_GUARDIAN/WS_GUARDIAN_PLUS.asmx` |
| `ToledoGuardian:ExportTicketSoapAction` | header `SOAPAction` | `http://toledobrasil.com.br/WS_Guardian/ExportaTicketParametro` |
| `ToledoGuardian:DefaultProduto` / `DefaultCodigo` | `produto` / `codigo` do envelope | `WS G` / `01` |
| `ToledoGuardian:TimeoutSeconds` | timeout SOAP | 30 |
| `ExternalServices:ToledoOcrImage:BaseUrl` | API de imagem OCR | `http://localhost:5201` (não definido no `appsettings.Production.json`) |
| `ExternalServices:ToledoOcrImage:TimeoutSeconds` | timeout da imagem | 30 |
| `ExternalServices:ToledoOcrImage:MaxUploadAttempts` | tentativas no FileManager | 3 |
| `FileStorage:BaseStoragePath` | pasta física das imagens | `./storage` |

---

## 9. Pontos de atenção

Itens observados no código que podem orientar os próximos ajustes.

**Resolvidos:**

- ~~Entrada/saída das imagens dependia de `Ticket.TipoOperacao == 2`~~, campo que vem nulo, e todas as imagens iam como entrada. Agora o sentido vem do `TipoOperacaoCodigo` da operação atual (ver 5.6).
- ~~Cada chamada regravava todas as integrações OCR do ticket~~ em `TB_TOLEDO_OCR` e `TB_UPLOADS`, duplicando as de pesagens anteriores e reenviando as imagens (1 s de espera por imagem repetida). Agora só a operação atual é gravada. Se a Toledo deixar de chamar em alguma pesagem, as imagens dessa pesagem não são recuperadas na chamada seguinte.

- ~~O número do contêiner enviado em `<Conteiner>` não era gravado~~: `TB_TOLEDO_OCR.PLACAOCR` ficava `NULL` na leitura de contêiner. Agora grava o número do contêiner (ver 5.7).

**Em aberto:**

- **Fotos com o mesmo nome no mesmo ticket são sobrescritas.** Todas as fotos do ticket vão para `UPLOADS/TOLEDO_OCR/TCK_{ticket}`. Se a Toledo usar o mesmo nome em operações diferentes (como no cenário contêiner, ou `##########_falha_permissao_usuario.JPG` no XML real), a segunda foto substitui a primeira no disco e as duas linhas de `TB_UPLOADS` passam a apontar para o mesmo arquivo.

1. **`AUTONUM_REFERENCIA` de `TB_UPLOADS` = número do ticket Toledo (comportamento esperado pelo banco).** O catálogo `TB_TIPO_PROCESSO` indica `TABELA_REFERENCIA = TB_REGISTRO` para os tipos 50 e 51, mas a view `VW_TOLEDO_FOTOS_OCR` liga `TB_UPLOADS.AUTONUM_REFERENCIA = TB_REGISTRO.TICKET_TOLEDO` e devolve o `AUTONUM_REG` como `IDREG`. O mesmo padrão aparece em `FN_TOLEDO_HIST_MOV` (`TB_TOLEDO_PESAGEM.TICKETID = TICKET_TOLEDO`) e `FN_TOLEDO_LiberaTicket` (`TB_TOLEDO_ERROS_EXPORTA_TICKET.TICKETID = TICKET_TOLEDO`). Trocar a referência para `AUTONUM_REG` quebraria a view. `TICKET_TOLEDO` é preenchido pelo trigger `TR_NUMTICKET_TOLEDO` com o `Codigo` do ticket convertido para número, que coincide com o `Sequencial` gravado pela API.
2. **Códigos de operação além de 2 e 3** são gravados como entrada, com warning. No banco, `FN_TOLEDO_LiberaTicket` tem um bloco que filtra `CODIGOOPERACAO = 2` e outro que filtra `CODIGOOPERACAO IN (3,5)`, o que sugere que o 5 seria saída. Porém os dois blocos estão sob `IF @ES='E'`, então na prática a function não separa entrada de saída (com `@ES='S'` não retorna nada). `FN_TOLEDO_HIST_MOV` trata qualquer código diferente de 2 como saída. O significado do código 5 precisa ser confirmado com a Toledo ou com quem mantém essas functions.
3. **Placa do teste:** a `plate` usada no teste (`CRY8819`, cavalo) é suposição; ver item 6.
4. **HTTP 200 quando o Guardian falha ou não retorna ticket.** A Toledo recebe `success: true` mesmo sem OCR e pesagem gravados. O detalhe fica só em `TB_TOLEDO_TICKET_LOG`.
5. **Placa e peso recebidos têm uso limitado.** Não vão para a Toledo. O peso só é usado se o XML não trouxer peso. A placa recebida é gravada como `PLACAOCR` em `TB_TOLEDO_PESAGEM`.
6. **`PLACACONVERGENTE` de `TB_TOLEDO_PESAGEM` compara com `PlacaCarreta`**, enquanto `TIPODAPLACA` é fixo em 303713 (cavalo). Se a Toledo enviar a placa do cavalo, o resultado é sempre 0. Vale confirmar qual placa a Toledo envia em `plate`.
7. **Campos fixos ou repetidos:** `TB_TOLEDO_PESAGEM.TIPODAPLACA = 303713`; `SEQUENCIAL = TICKETID` em `TB_TOLEDO_OCR` e `TB_TOLEDO_PESAGEM`. (`TB_TOLEDO_PESAGEM.SEQUENCIALOPERACAOTICKET`, antes fixo em `1`, passou a gravar o `Sequencial` da operação atual. Nenhum objeto do banco usa essa coluna.)
8. **Só o primeiro ticket** do retorno é processado para OCR, uploads e pesagem.
9. **Fusos horários misturados:** `DATA_RECEBIMENTO` e `DATA_GRAVACAO` em UTC (`DateTime.UtcNow`); `TB_UPLOADS.DATA_UPLOAD` com `GETDATE()` (local); `TB_TOLEDO_TICKET_LOG` com `SYSUTCDATETIME()`; `DATA` de OCR/pesagem com a hora do Guardian ou `UtcNow` como fallback.
10. **`TB_TOLEDO_TICKET_LOG.IdRegistro` tem significado diferente por fluxo.** Aqui é o `AUTONUM` de `TB_TOLEDO_PESAGEM_CONFIRMACAO`; no cadastro de ticket é o id do registro de origem. Consultas precisam filtrar por `TipoRequisicao`.
11. **Sem transação** entre as tabelas (ver seção 6).
12. **Operação "fantasma" no parse.** O XML da Toledo usa `<OperacaoTicket>` como contêiner de vários `<OperacaoTicket>`. `ParseOperacoes` captura também o contêiner, gerando uma operação com `Sequencial = null` (visível no primeiro item de `Operacoes` em `JsonCompleto.json`). Hoje não afeta o resultado porque as regras filtram por `PontoDeControle`/`TipoOperacaoCodigo` preenchidos.
13. **Regra de pré-cadastro diferente entre serviços.** `WeighingConfirmationService` usa `Contains("PRE")` ou `Contains("PRÉ")`; `ToledoExportaTicketErroService` usa `Equals("PRÉ-CADASTRO")` ou `Contains("PRE")`. `Contains("PRE")` também casaria pontos de controle que tenham "pre" no nome.
14. **Erros de validação do FileManager são repetidos** como se fossem transitórios (3 tentativas com espera).
15. **Resposta expõe dados de infraestrutura** (hostname, pasta de armazenamento, URL da API de imagem), e a rota `/v2` não exige autenticação.
16. **`ExternalServices:ToledoOcrImage` e `FileStorage` não existem em `appsettings.Production.json`.** Em produção valem os valores do `appsettings.json` (`http://localhost:5201` e `./storage`), a menos que sejam sobrescritos no servidor (variável de ambiente ou arquivo local). Os testes usam `https://nlt-guardian-cuo-val.ldc.local/Envia_Photo` e `D:/IIS/microled/storage/microledtemp`, o que sugere que o servidor tem esses valores configurados fora do repositório.
17. **`TB_UPLOADS`, `TB_ETAPA_PROCESSO`, `TB_TIPO_PROCESSO` e a sequence `dbo.Seq_TB_uploads` não têm script** em `scripts/`. São objetos existentes do `REDEXV2`, assim como o trigger citado na seção 1.
18. **`FN_TOLEDO_DADOS_OCR` declara `@TIPOPLACA CHAR(5)`**, mas os tipos de placa têm 6 dígitos (303712, 303713). A consulta tende a não encontrar linhas ou a dar erro de conversão. É uma function do banco, fora deste repositório.

---

## 10. Consultas úteis

```sql
-- Chamadas recebidas para um ticket
SELECT * FROM dbo.TB_TOLEDO_PESAGEM_CONFIRMACAO
WHERE TICKET = '0000095' ORDER BY AUTONUM DESC;

-- Log do ExportaTicketParametro dessas chamadas
SELECT l.*
FROM dbo.TB_TOLEDO_TICKET_LOG l
JOIN dbo.TB_TOLEDO_PESAGEM_CONFIRMACAO c ON c.AUTONUM = l.IdRegistro
WHERE l.TipoRequisicao = 'ExportaTicketParametro'
  AND c.TICKET = '0000095'
ORDER BY l.Id DESC;

-- Dados gravados a partir do retorno (TICKETID = Sequencial do Guardian)
SELECT * FROM dbo.TB_TOLEDO_ERROS_EXPORTA_TICKET WHERE TICKET_CODIGO = '0000095';
SELECT * FROM dbo.TB_TOLEDO_OCR      WHERE TICKETID = 95 ORDER BY AUTONUM;
SELECT * FROM dbo.TB_TOLEDO_PESAGEM  WHERE TICKETID = 95 ORDER BY AUTONUM;

-- Imagens OCR (50 = entrada, 51 = saída)
SELECT * FROM dbo.TB_UPLOADS
WHERE AUTONUM_REFERENCIA = 95 AND AUTONUM_TIPO_PROCESSO IN (50, 51)
ORDER BY AUTONUM_UPLOAD;

SELECT * FROM dbo.TB_FILES
WHERE RelativePath = 'UPLOADS/TOLEDO_OCR/TCK_0000095';
```

---

## 11. Teste de integração

`tests/Microled.As400.Tests/Integration/WeighingConfirmationSqlServerIntegrationTests.cs` executa o fluxo completo contra um SQL Server real. Ele usa a mesma composição de serviços do `Program.cs` e simula a Toledo no nível HTTP (ExportaTicketParametro e Envia_Photo). O parse SOAP, os repositórios e o FileManager são os reais.

- **Dados:** `tests/Microled.As400.Tests/Fixtures/Toledo/ExportaTicket_PesagemInicial_B2.xml` e `ExportaTicket_PesagemFinal_B3.xml`, montados a partir do `JsonCompleto.json` no formato do XML real da Toledo.
- **Cenário:** duas chamadas para o mesmo ticket (após B2 e após B3). O teste confere as sete tabelas e a etapa de cada upload contra `TB_ETAPA_PROCESSO`.
- **Registros mantidos:** nada é apagado. Cada execução usa `Sequencial = 9xxxxxxxx` e `Codigo = IT<Sequencial>`, impressos na saída com as consultas de conferência. Os arquivos ficam na pasta temporária do sistema (`microled-as400-it`).
- **Sem a variável de ambiente**, o teste aparece como ignorado e não acessa banco.
- **Validação por execução:** o teste lê as linhas do ticket antes e depois e valida só as criadas na execução atual. Assim, repetir a execução para o mesmo ticket não quebra as asserções.

```bash
export MICROLED_AS400_IT_CONNECTIONSTRING="Server=<host>,<porta>;Database=REDEXV2;User Id=<usuario>;Password=<senha>;TrustServerCertificate=True;"

# Cenário completo: ticket novo (IT<Sequencial>), pesagem inicial e final na mesma execução
dotnet test tests/Microled.As400.Tests --filter "FullyQualifiedName~PesagemInicialEFinal" --logger "console;verbosity=detailed"

# Ticket fixo: uma etapa por execução (Codigo = Sequencial com 7 dígitos, ex.: 995 -> 0000995)
MICROLED_AS400_IT_TICKET=995 MICROLED_AS400_IT_ETAPA=inicial dotnet test tests/Microled.As400.Tests --filter "FullyQualifiedName~TicketFixo" --logger "console;verbosity=detailed"
MICROLED_AS400_IT_TICKET=995 MICROLED_AS400_IT_ETAPA=final   dotnet test tests/Microled.As400.Tests --filter "FullyQualifiedName~TicketFixo" --logger "console;verbosity=detailed"
```

Com ticket fixo, cada execução acumula linhas no mesmo ticket. Só `TB_TOLEDO_ERROS_EXPORTA_TICKET` não repete, porque é deduplicada por `TICKET_CODIGO` + `GUID_ERRO`.

Cenários disponíveis no modo ticket fixo (`MICROLED_AS400_IT_CENARIO`):

| Cenário | Etapa | XML de teste | O que valida |
|---------|-------|--------------|--------------|
| `padrao` (padrão) | `inicial` | `ExportaTicket_PesagemInicial_B2.xml` | B2, operação 187, fotos de carreta e cavalo como entrada (50/29, 50/28) |
| `padrao` | `final` | `ExportaTicket_PesagemFinal_B3.xml` | B3, operação 188, fotos como saída (51/33, 51/32) |
| `conteiner` | `inicial` | `ExportaTicket_Conteiner_Entrada_B3.xml` | B3, operação 190, fotos de carreta, cavalo e contêiner como entrada (50/29, 50/28, 50/30), placa recebida BXC4D20 |
| `conteiner` | `final` | `ExportaTicket_Conteiner_Saida_B3.xml` | B3, operação 193, fotos de carreta, cavalo e contêiner como saída (51/33, 51/32, 51/34). O retorno traz as 6 leituras do ticket e só as 3 da saída são gravadas. O número do contêiner (`ABCD1234567`, enviado em `<Conteiner>`) é gravado em `TB_TOLEDO_OCR.PLACAOCR` |

```bash
MICROLED_AS400_IT_TICKET=997 MICROLED_AS400_IT_ETAPA=inicial MICROLED_AS400_IT_CENARIO=conteiner dotnet test tests/Microled.As400.Tests --filter "FullyQualifiedName~TicketFixo" --logger "console;verbosity=detailed"
```

---

↑ [Voltar à documentação](index.md)
