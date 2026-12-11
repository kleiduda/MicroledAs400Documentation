---
layout: default
title: Documentação Técnica – Microled.As400
---

# Documentação Técnica – Microled.As400

Documentação técnica da **Microled.As400.Api**: Web API .NET que integra o REDEXV2 (SQL Server) com o gateway **Chronos** (cadastros, tickets e Functional ACK) e com a balança **Toledo Guardian** (tickets, veículos, pesagem e OCR).

Este repositório é a **fonte única** da documentação do projeto.

## Mapa da API

| Área | Rotas | Documento |
|------|-------|-----------|
| Autenticação | `api/auth/*` | [AUTH.md](AUTH.md) |
| Tickets (Chronos) | `api/tickets/*` | [TICKETS_API.md](TICKETS_API.md) |
| Contrapartes | `api/counterparties/*` | [COUNTERPARTIES_API.md](COUNTERPARTIES_API.md) |
| Produtos | `api/v1/products/*` | [PRODUCTS_API.md](PRODUCTS_API.md) |
| Functional ACK | envio ao Chronos, `api/functional-ack/outbox` | [FUNCTIONAL_ACK.md](FUNCTIONAL_ACK.md) |
| Toledo Guardian | `api/toledo/*` | [toledo-integration.md](toledo-integration.md) |
| Confirmação de pesagem (Toledo → API) | `api/toledo/weighing-confirmation[/v2]` | [Contrato](toledo-weighing-confirmation.md) · [Fluxo interno](toledo-weighing-confirmation-fluxo-interno.md) |
| Arquivos | `api/filemanager/files` | [FILEMANAGER.md](FILEMANAGER.md) |
| Credenciais e AD | `api/credentials/*`, `api/active-directory/validate` | [CREDENTIALS_AD.md](CREDENTIALS_AD.md) |
| Saúde | `GET /health` | — |

## Banco e infraestrutura

- [Schema SQL Server](database/SQLServer.Schema.md)
- [Checklist de produção](PRODUCTION_DEPLOYMENT_CHECKLIST.md)
- [Chronos.ApiGateway](INFRA-HANDOFF.md)
- [Publicação no GitHub Pages](GITHUB_PAGES_SETUP.md)

## Exemplos de payload

A pasta `json-data/` traz payloads reais de produto (`Commodity.Json`) e de contrapartes (clientes, fornecedores e transportadoras).

---

*Última revisão contra o código: dezembro de 2026 (branch `develop`, commit `f3ad02b`).*
