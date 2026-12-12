# SPRINT-01 — Fase 0: nivelamento cirúrgico

**Janela:** 2 semanas · ~15h
**Objetivo:** uma API mínima, com DI, config validada e teste de integração, aberta como PR. É o termômetro — e o esqueleto do Fluxo.

> Nada de projeto descartável. Esta sprint já cria o repositório do Fluxo. Na Fase 1 a gente troca o repositório in-memory por EF Core **sem mudar o contrato** — e isso é uma aula de arquitetura por si só.

## Entregável

```
fluxo/
├── Fluxo.sln
├── src/
│   ├── Fluxo.Api/          # webapi
│   └── Fluxo.Domain/       # classlib (sem referência a ASP.NET)
└── tests/
    └── Fluxo.Tests/        # xunit
```

Com:

- `GET /health` respondendo `200` com nome e versão da app (vindos de config)
- `GET /api/contas` e `POST /api/contas` funcionando sobre um repositório **in-memory** registrado no DI
- `CancellationToken` propagado em todos os handlers
- Teste de integração cobrindo `health` e o ciclo `POST → GET` de contas
- README com "como rodar" em 3 comandos

## Tarefas

### 1. Ambiente e repositório (~1h30)
- [x] `dotnet --list-sdks` → anotar a versão instalada (se não tiver a LTS, instalar) — **10.0.404 LTS**
- [x] `git init` e `dotnet new gitignore` (não escreva `.gitignore` à mão)
- [x] Criar a solution e os três projetos com `dotnet new` — build e test verdes; refs Api→Domain e Tests→ambos
- [ ] README inicial: o que é o Fluxo (2 linhas) + como rodar
- [x] Commit: `chore: cria estrutura inicial da solution` — `78f6d87`

### 2. Domínio (~2h)
- [ ] `Dinheiro`: `readonly record struct Dinheiro(decimal Valor, string Moeda)` com validação no construtor (moeda de 3 letras, `Valor` finito)
- [ ] `Conta`: `record Conta(Guid Id, Guid UsuarioId, string Nome, string Instituicao, Dinheiro SaldoInicial)`
- [ ] Método de fábrica `Conta.Criar(...)` validando nome/instituição não vazios
- [ ] Testes de unidade do domínio (não precisa de WebApplicationFactory aqui)

> **Por que `record`:** igualdade por valor, imutabilidade, e você para de escrever `Equals`/`GetHashCode` à mão. **Por que `decimal`:** `0.1 + 0.2 != 0.3` em `double`, e dinheiro não admite esse erro.

### 3. DI e config (~2h)
- [ ] `IContaRepository` no domínio (contrato) + `ContaRepositoryEmMemoria` na API (implementação)
- [ ] Registrar com o ciclo de vida **correto** e saber justificar: por que `Singleton` aqui quebra? (dica: estado mutável + concorrência)
- [ ] `AppOptions { Nome, Versao, MaxContasPorUsuario }` ligado a `appsettings.json`
- [ ] `builder.Services.AddOptions<AppOptions>().Bind(...).ValidateDataAnnotations().ValidateOnStart()`
- [ ] `GET /health` devolvendo os valores via `IOptions<AppOptions>`

### 4. Endpoints (~2h)
- [ ] `POST /api/contas` — recebe DTO, valida, chama o domínio, devolve `201` + `Location`
- [ ] `GET /api/contas` — devolve lista
- [ ] `CancellationToken` em todos os handlers, repassado até o repositório
- [ ] Erro de negócio vira `ProblemDetails` (não `throw` genérico)

> **Regra:** nenhum `async void`. Nenhum `.Result`/`.Wait()`. Se travar, é bug de desenho, não de sintaxe.

### 5. Teste de integração (~3h)
- [ ] `WebApplicationFactory<Program>` com `Program` acessível (`public partial class Program { }`)
- [ ] Teste de `GET /health` → `200` + corpo com nome/versão
- [ ] Teste `POST /api/contas` → `201`, depois `GET /api/contas` contém a conta criada
- [ ] Teste de erro: `POST` com nome vazio → `400` com `ProblemDetails`
- [ ] `dotnet test` verde

> **Por que testar pela borda HTTP:** testa DI, serialização, validação e domínio juntos — o que quebra de verdade em produção.

### 6. Git profissional (~2h)
- [ ] Branch `feat/contas-endpoint`
- [ ] Commits pequenos em conventional commits (`feat:`, `test:`, `chore:`, `docs:`)
- [ ] Push para o GitHub e abrir **PR para `main`**
- [ ] No PR: o que mudou, como testar, o que ficou de fora e por quê
- [ ] Fazer **self-review** no PR antes de mergear (leia seu próprio diff como se fosse de outra pessoa)

### 7. Diário de decisões (~1h30, diluído)
- [ ] Criar `docs/diario/` e escrever 3 entradas:
  1. Por que repositório in-memory agora e EF Core depois
  2. Por que `decimal` e não `double`
  3. Por que `Postgres` e não SQL Server

## Critérios de aceite

- [ ] `dotnet build` sem warnings novos
- [ ] `dotnet test` verde (mínimo 4 testes)
- [ ] `GET /health` responde com dados de configuração
- [ ] `POST`/`GET /api/contas` funcionam e estão testados
- [ ] Opções validadas no start (provo: removo `Nome` do appsettings e a app **não sobe**)
- [ ] PR mergeado na `main`
- [ ] README permite outra pessoa rodar sem te perguntar nada

## Estudo dirigido (2h — só isto)

1. **Records vs classes** — quando cada um (30 min)
2. **Ciclos de vida no DI** — singleton/scoped/transient e a pegadinha do captive dependency (40 min)
3. **`IOptions` vs `IOptionsSnapshot` vs `IOptionsMonitor`** — e por que `IOptions` em singleton é seguro (25 min)
4. **`CancellationToken`** — de onde vem, como propagar, o que acontece se ignorar (25 min)

## Armadilhas que eu quero que você reconheça depois

| Sintoma | Causa provável |
|---|---|
| Contas "somem" ou aparecem duplicadas entre requisições | Repositório in-memory como `Scoped` (cada request tem o seu) — ou `Singleton` com `List<T>` sem lock |
| Opção chega `null` no handler | Bind não registrado, ou `IOptions` injetado no lugar de `IOptionsSnapshot` esperando recarregar |
| Teste passa isolado e falha na suíte | Estado compartilhado entre testes — `WebApplicationFactory` reutilizada sem limpar o repositório |
| `Task` cancelada sem motivo aparente | `CancellationToken` de request repassado para trabalho que deveria sobreviver ao request |

## Se sobrar tempo (não é obrigatório)

- Adicionar `docker compose` só com Postgres, para a Fase 1 já começar pronta
- Escrever o primeiro ADR a partir de uma entrada do diário (`docs/adr/`)
