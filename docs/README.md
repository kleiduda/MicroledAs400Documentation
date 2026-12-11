# Visão Geral – Microled.As400

Documentação técnica do projeto **Microled.As400**. Página inicial: [index.md](index.md).

---

## Arquitetura da aplicação

| Projeto | Papel |
|---------|-------|
| `Microled.As400.Api` | Controllers, autenticação JWT, policies, health check, Swagger |
| `Microled.As400.Business` | Serviços e use cases (tickets, cadastros, Toledo, ACK, FileManager) |
| `Microled.As400.Application` | DTOs, interfaces, validadores, constantes |
| `Microled.As400.Domain` | Entidades, enums, options |
| `Microled.As400.Infrastructure` | Repositórios Dapper (SQL Server), clients HTTP/SOAP (Chronos, Toledo, imagem OCR), armazenamento em disco |
| `Chronos.ApiGateway` | Reverse proxy YARP separado ([INFRA-HANDOFF.md](INFRA-HANDOFF.md)) |

Integrações externas:

| Sistema | Direção | Documento |
|---------|---------|-----------|
| Gateway Chronos — ShipmentTicket | API → Chronos (envio de ticket) | [TICKETS_API.md](TICKETS_API.md) |
| Gateway Chronos — Functional ACK | API → Chronos (ACK de cadastros) e Chronos → API (callback de ticket) | [FUNCTIONAL_ACK.md](FUNCTIONAL_ACK.md) |
| Toledo Guardian (SOAP) | API → Guardian | [toledo-integration.md](toledo-integration.md) |
| Toledo (confirmação de pesagem) | Toledo → API | [toledo-weighing-confirmation.md](toledo-weighing-confirmation.md) |
| Toledo Envia_Photo (imagens OCR) | API → Toledo | [toledo-weighing-confirmation-fluxo-interno.md](toledo-weighing-confirmation-fluxo-interno.md) |
| Active Directory (LDAP) | API → AD | [CREDENTIALS_AD.md](CREDENTIALS_AD.md) |

---

## Documentos

### APIs e fluxos

| Documento | Conteúdo |
|-----------|----------|
| [AUTH.md](AUTH.md) | Token JWT, refresh, scopes e policies |
| [TICKETS_API.md](TICKETS_API.md) | Recepção de ticket (direto e via `FN_INTEGRA_TICKET_*`), versionamento, envio ao gateway e callback |
| [COUNTERPARTIES_API.md](COUNTERPARTIES_API.md) | Cadastro, consulta e listagem de contrapartes |
| [PRODUCTS_API.md](PRODUCTS_API.md) | Cadastro, consulta e listagem de produtos |
| [FUNCTIONAL_ACK.md](FUNCTIONAL_ACK.md) | Envio do Functional ACK ao Chronos, retry e auditoria |
| [toledo-integration.md](toledo-integration.md) | Endpoints Guardian: ticket, troca de fluxo, veículos, exportação, manutenção, liberação, display, cancela, etiqueta, sandbox |
| [toledo-weighing-confirmation.md](toledo-weighing-confirmation.md) | Contrato da confirmação de pesagem para a Toledo |
| [toledo-weighing-confirmation-fluxo-interno.md](toledo-weighing-confirmation-fluxo-interno.md) | O que a API grava em cada tabela ao receber a pesagem, cenários de falha e testes |
| [FILEMANAGER.md](FILEMANAGER.md) | Upload e download de arquivos |
| [CREDENTIALS_AD.md](CREDENTIALS_AD.md) | Credenciais do banco, criptografia e validação no AD (substitui o WsChronos) |

### Banco e infraestrutura

| Documento | Conteúdo |
|-----------|----------|
| [database/SQLServer.Schema.md](database/SQLServer.Schema.md) | Todas as tabelas, índices, functions usadas e tabelas legadas |
| [PRODUCTION_DEPLOYMENT_CHECKLIST.md](PRODUCTION_DEPLOYMENT_CHECKLIST.md) | O que revisar no `appsettings.Production.json` e `web.config` para PRD |
| [INFRA-HANDOFF.md](INFRA-HANDOFF.md) | Configuração do Chronos.ApiGateway |
| [GITHUB_PAGES_SETUP.md](GITHUB_PAGES_SETUP.md) | Publicação desta documentação |

---

## Como contribuir

1. Mudou um endpoint, um fluxo ou uma tabela no código? Atualize o `.md` correspondente neste repositório na mesma entrega.
2. Novas tabelas: atualize o script em `scripts/sqlserver/` da aplicação e [database/SQLServer.Schema.md](database/SQLServer.Schema.md).
3. **Não coloque segredos** (senhas, API keys, connection strings, IPs internos) nos documentos. Use placeholders como `<chave>`.
4. Preserve os links relativos e o rodapé "Voltar à documentação".

---

↑ [Voltar à documentação](index.md)
