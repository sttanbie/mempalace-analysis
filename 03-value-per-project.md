# 03 — Valor por Projeto Ativo

Mapeamento MemPalace × projetos ativos no ecossistema Sttan.

## 1. ScalperEA (Trading Bot — Phase 1)

**Fit: MÁXIMO do ecossistema.**

| Uso do MemPalace | Valor |
|---|---|
| `wing_scalper` → rooms: `strategy`, `backtest`, `execution` → hall_facts (setups validados), hall_events (cada trade), hall_advice (lições) | **ALTO** |
| Agente-diário `trader_journal` para registrar cada backtest | **ALTO** — trade journal automatizado (fecha P2 do cross-project mapping) |
| Entity graph: par × timeframe × setup × resultado | **CRÍTICO** — único projeto onde o knowledge graph temporal tem aplicação direta imediata |
| PreCompact hook antes de trocar de estratégia | **MÉDIO** |

**Por que é o maior fit:** Trading é inerentemente memory-hungry e repetitivo. Cada backtest gera dados que devem ser recuperados em backtests futuros. MemPalace foi literalmente desenhado para isso.

**Esforço estimado:** S (1-2h POC mining de um backtest existente)

---

## 2. KIA v2 (Sales Agent — Production)

**Fit: ALTO.**

| Uso do MemPalace | Valor |
|---|---|
| `wing_kia` por cliente/lead → hall_facts (BANT, budget, pain points) | **ALTO** — persiste contexto de leads entre conversas |
| Agente-diário `sdr_patterns` e `closer_patterns` | **ALTO** — complementa MetaClaw mapeado |
| Wing compartilhada `wing_revops_playbooks` com SPIN, BANT, GTM (Karpathy KB pattern) | **ALTO** |
| MCP tool direto no worker Python do KIA (não Claude Code) | **MÉDIO** — precisa wrapper |

**Risco específico:** KIA é production, Python worker. Integração seria via Python API (`from mempalace.searcher import search_memories`), não via Claude Code hooks.

**Conflito potencial:** Webhook duplicado (problema conhecido — atomic-task-checkout.md). MemPalace pode logar tasks completadas, mas não resolve o problema do lock.

---

## 3. Oasis Outbound (Prospecting SaaS — Production)

**Fit: MÉDIO.**

| Uso do MemPalace | Valor |
|---|---|
| `wing_oasis` → rooms por campanha → hall_events (cada envio, cada resposta) | **MÉDIO** |
| Entity graph: médico × CRM × especialidade × taxa de resposta | **ALTO** — substitui parte da lógica de enrichment atual |
| Agent diary `enrichment_patterns` | **MÉDIO** |

**Veredicto:** Não revoluciona o Oasis. Agrega no enrichment tracking e campaign learning. Scheduler APScheduler já resolveu o race condition via Atomic Task Checkout, então não há dor de memória urgente aqui.

**Esforço estimado:** M (2-4h POC)

---

## 4. Influencers AI Tech (Knowledge Extraction)

**Fit: NEAR-PERFECT. Segundo maior fit.**

| Uso do MemPalace | Valor |
|---|---|
| `wing_influencers` → rooms por influencer (karpathy, artem, addyosmani…) → halls (discoveries, advice, patterns) | **CRÍTICO** |
| Closets apontando para intelligence.md files | **ALTO** |
| Knowledge graph: influencer × padrão × projeto-onde-aplica | **CRÍTICO** — resolve o problema de "patterns isolados" mapeado em cross-project-opportunities-2026-04-06 |
| Mining batch dos 8 intelligence.md existentes via `mempalace mine` | **ALTO** — execução em 1 comando |

**Por que é perfeito:** O projeto **é** um knowledge base. MemPalace **é** infraestrutura de knowledge base. Match literal.

**POC recomendado:** 1 dia de trabalho total.
1. `pip install mempalace` em venv isolado
2. `mempalace init ./palace-influencers`
3. `mempalace mine ./influencers-ai-tech/ --mode general`
4. Query de teste: "karpathy knowledge base pattern"
5. Validar recall

---

## 5. Fluux ChatOps (Decision Phase)

**Fit: BAIXO.**

Projeto ainda em decision phase (Chatwoot vs AtendeChat). MemPalace poderia documentar as decisões mas não há volume suficiente para justificar a infraestrutura.

---

## 6. HR-Suite (Idea Stage)

**Fit: BAIXO — aguardar maturação.**

Se o projeto for adiante, MemPalace faz sentido como memory store de perfis de candidatos. Prematuro agora.

---

## 7. Materiais $100M Club (Reference Library)

**Fit: ALTO.**

| Uso do MemPalace | Valor |
|---|---|
| Mining dos 12 PDFs via `mempalace mine ~/100m-club/ --mode general` | **ALTO** — resolve P1 mapeado (compilar PDFs em wiki pesquisável) |
| Wings: `wing_100m_hormozi`, `wing_leo` → halls (frameworks, quotes, playbooks) | **ALTO** |

**Substitui parcialmente:** a necessidade de Obsidian integration (P1 do cross-project mapping).

---

## 8. Leo Knowledge Base (Reference)

**Fit: BAIXO.**

Já bem estruturado como Markdown. MemPalace agregaria pouco.

---

## Ranking de Fit por Projeto

| Rank | Projeto | Fit | Esforço | Impacto |
|------|---------|-----|---------|---------|
| 1 | **Influencers AI Tech** | Near-perfect | 1 dia | Validação do conceito para ecossistema |
| 2 | **ScalperEA** | Máximo | 1-2 dias | Fecha gap do trade journal |
| 3 | **Materiais $100M** | Alto | 4h | Transformar PDFs em KB pesquisável |
| 4 | **KIA v2** | Alto (risco) | 1 semana | Production, cuidado com breakage |
| 5 | **Oasis Outbound** | Médio | 1 semana | Não é dor principal agora |
| 6 | Fluux ChatOps | Baixo | - | Aguardar fase |
| 7 | HR-Suite | Baixo | - | Aguardar maturação |
| 8 | Leo KB | Baixo | - | Já suficiente como está |
