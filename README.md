# Fluxo

Controle financeiro pessoal que **importa o extrato OFX do banco**, deduplica os lançamentos, categoriza e mostra para onde o dinheiro foi.

Projeto carro-chefe do meu roadmap de evolução como dev back — um sistema só, construído em fatias verticais, do zero ao deploy.

## Status

**Fase 0 — nivelamento cirúrgico** (semana 1–2)

| Fase | Foco | Status |
|---|---|---|
| 0 | C# moderno, DI, config, 1º PR | 🚧 em andamento |
| 1 | API + EF Core + parser OFX + auth + testes | ⬜ |
| 2 | Docker, CI, deploy real | ⬜ |
| 3 | Blazor, jobs, produto com usuário real | ⬜ |
| 4 | Load test, Outbox, mensageria, ADRs | ⬜ |

## Documentos

- [`ROADMAP.md`](./ROADMAP.md) — as 4 fases, o ritual semanal e as regras
- [`PROJECT.md`](./PROJECT.md) — escopo, domínio, decisões técnicas e o problema OFX
- [`SPRINT-01.md`](./SPRINT-01.md) — a sprint atual, com critérios de aceite
- [`docs/adr/`](./docs/adr/) — decisões arquiteturais registradas
- [`docs/diario/`](./docs/diario/) — diário de decisões

## Como rodar

> Ainda não implementado — preenchido na SPRINT-01.

```bash
dotnet build
dotnet test
dotnet run --project src/Fluxo.Api
```

## Stack

.NET (LTS) · ASP.NET Core · EF Core · PostgreSQL · xUnit · Testcontainers · Docker · GitHub Actions · Blazor
