# Fluxo — PROJECT.md

> Nome de trabalho: **Fluxo**. Trocar é barato agora, caro depois. Se não gostar, decida antes do primeiro deploy.

## 1. O que é

App web de controle financeiro pessoal que **importa o extrato OFX do banco**, categoriza os lançamentos e mostra para onde o dinheiro foi.

Não é um app de "anotar gastos". O valor está em **não digitar nada**: o dado vem do banco, o sistema deduplica, categoriza e resume.

**Usuário:** você + 1 pessoa real testando na Fase 3 (amigo/familiar). Isso força decisões de UX e de isolamento de dados que projeto de tutorial não força.

## 2. Escopo do MVP (entregue até o fim da Fase 1)

- [ ] Cadastro e login de usuário — cada usuário só vê os próprios dados
- [ ] Contas bancárias (nome, instituição, saldo inicial)
- [ ] Upload de arquivo OFX e criação das transações
- [ ] **Deduplicação**: reimportar o mesmo extrato não duplica nada
- [ ] Categorias (com hierarquia opcional) e categorização manual de transações
- [ ] Listagem de transações com filtro por período/conta/categoria + paginação
- [ ] Resumo do período: total de entradas, saídas e gasto por categoria

## 3. Fora de escopo (backlog, não é agora)

| Item | Quando |
|---|---|
| Transferência entre contas próprias | v2 (pós-MVP) |
| Regras de categorização automática (contains/regex) | v2 |
| Importação de CSV/planilha | v2 |
| Fatura de cartão e parcelamento | v2 |
| Orçamento mensal e alertas | v3 |
| Open Finance / integração direta com banco | não |
| Multi-moeda | não |
| App mobile | não |

Regra: **qualquer ideia nova vai para esta tabela**, não para a sprint atual. Escopo cresce; tempo não.

## 4. Modelo de domínio

```
Usuario 1─N Conta 1─N Transacao N─1 Categoria
                    └─N─ Importacao
```

| Entidade | Campos essenciais |
|---|---|
| `Usuario` | id, nome, email, senha (hash) |
| `Conta` | id, usuarioId, nome, instituicao, saldoInicial (`Dinheiro`) |
| `Transacao` | id, contaId, fitId, data (`DateOnly`), valor (`Dinheiro`, com sinal), memo, categoriaId? |
| `Categoria` | id, usuarioId, nome, tipo (Receita/Despesa), categoriaPaiId? |
| `Importacao` | id, contaId, nomeArquivo, hashArquivo, periodoInicio, periodoFim, importadas, ignoradas, status |

### Invariantes (o que o domínio **garante**, não o controller)

1. Dinheiro é `decimal`, **nunca** `double`/`float`. Encapsulado em `Dinheiro`.
2. `Transacao` pertence a exatamente uma `Conta`; a conta define o dono.
3. **`FITID` é único por conta** → índice único `(ContaId, FitId)` no banco. A idempotência mora no banco, não no `if`.
4. Importar o mesmo arquivo duas vezes resulta em **0 transações novas** e `Importacao.Status = SemNovidades`.
5. Nenhuma transação existe sem importação de origem (rastreabilidade: de onde veio esse dado?).

## 5. O problema OFX (o coração técnico do projeto)

Isto é o que faz o projeto não ser CRUD de tutorial. Leia antes de codar a Fase 1:

- **Existem duas famílias de OFX.** A 1.x é **SGML**: tags sem fechamento (`<MEMO>Padaria`). `XDocument`/`XmlReader` **quebram** nela. A 2.x é XML válido. A maioria dos bancos brasileiros emite SGML com header `OFXHEADER:100`.
- **Encoding.** O header declara `ENCODING:1252` ou `CHARSET:1252` (Windows-1252), mas o arquivo pode vir em UTF-8. Se os acentos do `MEMO` vierem quebrados, é isso.
- **Datas.** `DTPOSTED` vem como `YYYYMMDDHHMMSS[.sss][TZ:offset]`. Na v1 guarde `DateOnly` (data do lançamento) — isso evita o inferno de timezone. Se um dia precisar da hora, aí sim vira `DateTimeOffset`.
- **`FITID` não é confiável em todo banco.** Uns repetem, uns mudam entre exportações. Estratégia:
  - chave primária de dedupe = `(ContaId, FitId)` quando o FITID existe;
  - fallback = hash de `(conta, data, valor, memo)` quando não existe.
  - **Isso é um ADR** (ADR-003). Escreva o raciocínio, não só o código.
- **`TRNAMT`** pode vir com vírgula ou ponto e com sinal negativo. Trate com `CultureInfo.InvariantCulture` e teste com fixture real.

**Regra de ouro:** comece pelos **seus próprios extratos reais**, salvos como fixtures versionadas em `tests/Fixtures/ofx/`. Não invente arquivo sintético — o banco real sempre tem uma surpresa.

## 6. Decisões técnicas

| Decisão | Escolha | Por quê |
|---|---|---|
| Runtime | .NET 10 LTS | Confirme com `dotnet --list-sdks`. LTS = suporte longo, sem surpresa de upgrade no meio do roadmap. |
| API | ASP.NET Core com **Controllers** | Minimal API é ótima, mas Controller é o que você vai ler e manter em codebase de empresa. Aprender o formato "de mercado" primeiro. |
| Banco | **PostgreSQL** (Npgsql) | Grátis, roda em Docker, Testcontainers tem suporte de primeira, free tier em qualquer PaaS. |
| ORM | EF Core com migrations | Migrations versionadas no repo; nunca `EnsureCreated` em produção. |
| Testes | xUnit + `WebApplicationFactory` + Testcontainers | Integração com Postgres real > mock de DbContext. |
| Asserções | **Shouldly** (evite FluentAssertions v8+) | FluentAssertions v8+ passou a exigir licença paga para uso comercial. Não crie dívida jurídica num projeto de estudo. |
| Logs | Serilog (JSON em produção) | |
| Front (Fase 3) | **Blazor Web App, Interactive Server** | Mesma linguagem, sem contexto novo de JS/build. Trocar para React depois é possível porque a API já é o contrato. |
| Deploy | 1 PaaS (Render / Fly.io / Azure Container Apps) | Escolha na Fase 2, **verifique o free tier do dia** e registre em ADR-002. Não decida agora no escuro. |

## 7. Definition of Done (vale para toda fatia)

Uma feature só está pronta quando:

1. Tem **teste automatizado** cobrindo o caminho feliz e pelo menos um erro de negócio.
2. `README` ou `ADR` explica a decisão não óbvia.
3. `dotnet build` e `dotnet test` passam local **e** no CI (a partir da Fase 2).
4. Está **deployada** (a partir da Fase 2) — não vale "funciona na minha máquina".
5. Passou por **PR** com descrição do que mudou e por quê (mesmo sendo PR de você para você; o hábito é o objetivo).

## 8. Riscos conhecidos

| Risco | Mitigação |
|---|---|
| Parser OFX virar buraco sem fundo | **Timebox de 1 semana** na Fase 1. Escopo: 2 bancos reais. O que não couber vira backlog. |
| Escopo crescer ("seria legal ter...") | Toda ideia vai para a tabela do item 3. Sem exceção. |
| Fase 3 consumir a Fase 4 | Blazor só entra na semana 15. Antes disso, API + Swagger é o suficiente. |
| Perder o ritmo semanal | O diário de decisões é o termômetro: 3 dias sem escrever = sprint travada. |
