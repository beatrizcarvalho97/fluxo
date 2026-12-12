# Fluxo — ROADMAP.md

> **Tese:** seu gargalo não é conteúdo, é prova. Um projeto só, em fatias verticais, colocado no ar e defendido por você.
>
> **Ritmo:** 5–10h/semana · ~26 semanas · as datas são relativas (semana 1 começa quando você começar).

## Regras que não se negociam

1. **Um projeto só.** Nada de projetinho paralelo "só pra aprender X".
2. **Fatia vertical.** Toda entrega = feature + teste + (a partir da Fase 2) deploy.
3. **Nada entra sem teste e sem doc atualizada.**
4. **Atrasou? Corte escopo, não corte teste nem deploy.** Escopo é negociável; qualidade não.
5. **Diário de decisões, 30 min/dia.** É a matéria-prima dos ADRs e da entrevista.

## Ritual semanal

| Bloco | Tempo | O que fazer |
|---|---|---|
| Estudo dirigido | 2h | **Só** o que a sprint atual exige. Curso aleatório é procrastinação disfarçada. |
| Construção | 4–5h | A fatia da sprint, de ponta a ponta. |
| Diário de decisões | 30 min/dia | Uma decisão por dia: o que decidi, quais alternativas, por quê. |

---

## Fase 0 — Nivelamento cirúrgico · semanas 1–2 · ~15h

**Objetivo:** termômetro. Provar que você consegue montar um projeto do zero com DI, config, `async` correto e teste — e abrir seu primeiro PR.

**Conteúdo:** C# moderno de verdade (records, nullable reference types, `async/await` com `CancellationToken`, nunca `async void`), DI nativa e ciclos de vida, `IOptions`/`IOptionsSnapshot`/`IOptionsMonitor`, logging estruturado, Git profissional (branch, PR, conventional commits).

**Prova:** API mínima com DI + config validada + teste de integração + **primeiro PR mergeado**.

➡️ Detalhe em [`SPRINT-01.md`](./SPRINT-01.md).

## Fase 1 — A API que não é CRUD de tutorial · semanas 3–9 · ~50h

**Objetivo:** o MVP do `PROJECT.md` funcionando, com auth e suíte de testes.

| Sprint | Entrega |
|---|---|
| 1.1 | EF Core + Postgres, migrations, `Conta` e `Transacao` persistidas (troca o repositório in-memory por real — mesmo contrato) |
| 1.2 | **Parser OFX** (SGML + XML, encoding, datas, valores) com fixtures reais e testes de unidade. *Timebox: 1 semana.* |
| 1.3 | Importação: upload, dedupe por `(ContaId, FitId)`, registro de `Importacao`, idempotência provada por teste |
| 1.4 | Auth: usuário, hash de senha, JWT, policies, isolamento de dados por usuário (teste que prova que A não vê dado de B) |
| 1.5 | Categorias, categorização manual, listagem com filtros + paginação, resumo por categoria |

**Conteúdo:** middleware, `ProblemDetails`, validação, versionamento, modelagem EF (N+1, `AsNoTracking`, transações, índices), auth, `WebApplicationFactory`, Testcontainers.

**Prova:** API do Fluxo com auth, OFX importando de verdade e suíte verde rodando no CI.

## Fase 2 — Do "funciona na minha máquina" ao deploy · semanas 10–14 · ~37h

**Objetivo:** fechar o buraco que você mesmo apontou. Ter algo no ar que você **opera**.

| Sprint | Entrega |
|---|---|
| 2.1 | Dockerfile multi-stage + `docker compose` (API + Postgres), imagem enxuta |
| 2.2 | GitHub Actions: build, test, publish de imagem, gate de PR |
| 2.3 | Deploy real + migrations no deploy + secrets + health checks |
| 2.4 | Serilog em JSON, OpenTelemetry básico, README com diagrama e URL |

**Prova:** **URL pública + pipeline verde + README com diagrama.** Aqui você deixa de ser "quem sabe C#" e passa a ser "quem colocou um sistema no ar".

## Fase 3 — Full stack + produto usável · semanas 15–20 · ~45h

**Objetivo:** alguém que não é você usa o sistema.

| Sprint | Entrega |
|---|---|
| 3.1 | Blazor Web App (Interactive Server): login, lista de contas, upload de OFX |
| 3.2 | Listagem de transações com filtros, paginação e edição de categoria |
| 3.3 | Dashboard: gasto por categoria no período (gráfico simples) |
| 3.4 | Jobs em background (Hangfire/Quartz): recategorização em lote, geração de resumo |
| 3.5 | Cache com Redis onde **medir** que precisa (não por moda) |

**Prova:** produto ponta a ponta com **1 usuário real** testando. Colete o feedback e transforme em issues.

## Fase 4 — Mentalidade pleno · semanas 21–26 · ~45h

**Objetivo:** deixar de "fazer funcionar" e passar a "saber o que acontece quando quebra".

| Sprint | Entrega |
|---|---|
| 4.1 | Load test com k6 no endpoint de importação e no de listagem |
| 4.2 | Idempotência explícita, retries com backoff, **Outbox pattern** para notificações |
| 4.3 | Mensageria (RabbitMQ) para o job de categorização — e um ADR explicando **por que só agora** |
| 4.4 | Observabilidade: dashboard, alerta, e um **postmortem simulado** de incidente |
| 4.5 | 3–5 ADRs consolidados + **case de 10 min** + mock interview comigo |

**Prova:** 3–5 ADRs + postmortem + case de 10 min explicando o sistema e as decisões.

---

## Como usar este arquivo

- Marque as sprints conforme fecha. `[x]` é registro de prova, não de esforço.
- Se uma sprint passar de 2 semanas, **corte escopo** e registre no backlog do `PROJECT.md`.
- Ao fim de cada fase, releia o `PROJECT.md`: o domínio mudou? As decisões ainda fazem sentido?

## Progresso

- [ ] Fase 0 — semanas 1–2
- [ ] Fase 1 — semanas 3–9
- [ ] Fase 2 — semanas 10–14
- [ ] Fase 3 — semanas 15–20
- [ ] Fase 4 — semanas 21–26
