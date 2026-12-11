# Checklist de Configuração para Produção — Microled.As400.Api

## Cenário

A infra já roda o projeto em **HML** e vai promover para **PRD**. Não é instalação do zero: App Pool, site, bindings e hosting bundle já existem (ver `PUBLISH_IIS.md` no repositório da aplicação). Este documento cobre só o que muda em **`appsettings.Production.json`** e no **`web.config`**.

### Ponto de partida

O HML roda com `ASPNETCORE_ENVIRONMENT=Validation`, usando um `appsettings.Validation.json` **mantido pela infra no servidor** (não está no repositório). O `appsettings.Production.json` versionado é um esqueleto com placeholders e **não reflete os valores reais de HML**.

Por isso, o primeiro passo é a infra **copiar todos os campos do `appsettings.Validation.json` (HML) para o `appsettings.Production.json`** e depois aplicar os ajustes de PRD abaixo.

## `appsettings.Production.json` — campos a revisar para PRD

| Campo | Situação em HML | O que fazer em PRD |
|---|---|---|
| `ToledoGuardian:BaseUrl` | Aponta para o Guardian de validação (host com `-val`) | Trocar para o endpoint de produção do Guardian. Confirmar a URL com o time da Toledo |
| `Persistence:SqlServer:ConnectionString` | Banco REDEXV2 de HML | Confirmar com infra o servidor, banco e usuário de PRD |
| `Jwt:SecretKey` | Placeholder no arquivo versionado | Gerar chave nova e exclusiva de PRD. Nunca reaproveitar a de HML |
| `Cors:AllowedOrigins` | Domínio do front de HML | Confirmar o domínio do front de PRD |
| `FileStorage:BaseStoragePath` | Ausente → herda `./storage` | Definir caminho absoluto de PRD, **fora** da pasta de deploy (ver alerta abaixo) |
| `ExternalServices:ToledoOcrImage` | Ausente → `http://localhost:5201` | Adicionar a seção com a URL real do serviço de imagem OCR (Envia_Photo) |
| `ExternalServices:FunctionalAck` / `ShipmentTicketGateway` (`BaseUrl`, `ApiKey`) | Gateway Chronos de integração | Confirmar com o time Chronos/LDC se PRD usa outro gateway e outra `ApiKey` |
| `CHRONOS_GATEWAY_APIKEY` | — | Obrigatória: sem ela a API não sobe |
| `Ldap:Server` | Domínio AD corporativo | Confirmar que o servidor de PRD alcança o mesmo domínio |
| `Crypto:MasterKey` / `Crypto:IV` | Mesmos valores do WsChronos | Só trocar se nada já criptografado com a chave atual precisar ser lido em PRD |

## `web.config` — conferir com infra

```xml
<aspNetCore processPath="dotnet"
            arguments=".\Microled.As400.Api.dll"
            stdoutLogEnabled="false"
            stdoutLogFile=".\logs\stdout"
            hostingModel="inprocess">
  <environmentVariables>
    <environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Production" />
  </environmentVariables>
</aspNetCore>
```

- Garantir que o servidor de PRD tenha sua própria cópia do `appsettings.Production.json`, ou sobrescrever campos sensíveis por variáveis de ambiente do App Pool (`Jwt__SecretKey`, `Persistence__SqlServer__ConnectionString` etc.; `__` substitui `:`).
- Conferir `processPath` e `arguments` com a forma de publicação usada em HML (self-contained ou framework-dependent).
- Manter `stdoutLogEnabled="false"`. A pasta `logs` fica dentro do diretório de publish e é apagada num redeploy que recria a pasta.

## ⚠️ Ponto crítico

`FileStorage:BaseStoragePath` precisa ser um caminho absoluto **fora** da pasta de deploy. Os scripts `publish.ps1`/`publish.sh` recriam o diretório da aplicação; com `./storage`, todos os arquivos do FileManager (inclusive as imagens OCR da Toledo) são apagados no próximo deploy. O App Pool precisa de permissão de escrita nessa pasta.

## Outros pontos

- `api/toledo/weighing-confirmation/v2` é anônima. Avaliar restrição por rede/firewall em PRD.
- O Swagger fica habilitado em `Production` (`Program.cs`).
- O login JWT usa um usuário fixo no código ([AUTH.md](AUTH.md)).

## Checklist antes de subir

- [ ] `ToledoGuardian:BaseUrl` apontando para o Guardian de PRD
- [ ] `Jwt:SecretKey` exclusivo de PRD
- [ ] `FileStorage:BaseStoragePath` absoluto, fora da pasta de publish, com permissão de escrita ao App Pool
- [ ] Seção `ExternalServices:ToledoOcrImage` com a URL real em PRD
- [ ] `CHRONOS_GATEWAY_APIKEY` e `ExternalServices:*:ApiKey` confirmadas
- [ ] `Persistence:SqlServer` apontando para o banco de PRD
- [ ] Domínio correto em `Cors:AllowedOrigins`
- [ ] `web.config` de PRD conferido (paths, hosting model, variáveis de ambiente)

---

↑ [Voltar à documentação](index.md)
