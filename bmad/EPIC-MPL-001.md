# EPIC-MPL-001 — MemPalace Integration: Persistent Memory Layer for Sttan Ecosystem

**Status:** Draft (sandbox — aguardando validação kaizen)
**Sprint:** MPL-Sprint-1 (Validation), MPL-Sprint-2 (AIOS Core), MPL-Sprint-3 (Cross-Project), MPL-Sprint-4 (Product Integration)
**Owner:** @pm (Morgan)
**Created:** 2026-04-08
**Source:** `D:/Projetos/03 Sandbox/mempalace-analysis/`
**External Reference:** https://github.com/milla-jovovich/mempalace
**Related Epic:** `D:/Projetos/03 Sandbox/curated-project-standard/bmad/EPIC-CPS-001.md` — CPS Sprint 2 depende de MPL Sprint 1+2 (capture layer); resto do CPS é independente

---

## Objetivo

Integrar MemPalace como camada complementar de memória semântica + knowledge graph ao ecossistema Sttan, começando por validação isolada (Influencers POC) e expandindo controladamente para AIOS core, projetos ativos e produtos comerciais.

**Visão:** Cada projeto Sttan tem memória persistente cross-session. Cada agente AIOS acumula expertise em diários. O Corporate Multi-Agent OS oferece "memória local-first" como diferencial competitivo.

---

## Contexto

### Diagnóstico

MemPalace é um sistema de memória local em Python (ChromaDB + SQLite) com:
- Arquitetura hierárquica Wings → Rooms → Halls → Closets/Drawers
- 96.6% recall em LongMemEval (raw mode)
- 19 MCP tools nativas + 2 hooks Claude Code
- Knowledge graph temporal SQLite
- Agentes especialistas com diários persistentes
- Zero API cost, MIT, local-first

### Análise (sandbox)

| Documento | Conteúdo |
|-----------|----------|
| `01-overview.md` | O que é, features, tech stack, caveats |
| `02-value-myaios-core.md` | Valor para framework core (+5 pontos no scoring ESS) |
| `03-value-per-project.md` | Ranking de fit: Influencers (1º) > ScalperEA (2º) > $100M (3º) |
| `04-value-per-squad.md` | 15 squads beneficiados; kaizen como meta-validador |
| `05-risks-conflicts.md` | Conflitos: memory atual, mcpvault, Obsidian, precompact ESS-2.2 |
| `06-recommendation.md` | Priorização P0-P3 + sequência executiva |
| `possibilities/POSS-01..10` | 10 possibilidades específicas mapeadas |

### Caveats Críticos

1. **AAAK lossy** — autores admitiram em abril 2026; usar apenas raw mode
2. **Headline 96.6%** é raw mode, não AAAK
3. **Conflito potencial** com `precompact_hook` AIOS já implementado em ESS-2.2

### Constitutional Compliance

| Artigo | Compliance | Notas |
|--------|------------|-------|
| I (CLI First) | ✅ | MemPalace é CLI-first; UI inexistente |
| II (Agent Authority) | ✅ | Plugin install requer @devops |
| III (Story-Driven) | ✅ | Este epic + stories abaixo |
| IV (No Invention) | ✅ | Toda story rastreia para POSS-XX em sandbox |
| V (Quality First) | ✅ | Lint/test/build requirements aplicam-se |
| VI (Absolute Imports) | ✅ | Wrappers Python usam absolute imports |

---

## Critério de Priorização

| Sprint | Foco | Stories | Impacto | Esforço |
|--------|------|---------|---------|---------|
| **Sprint 1** | Validation Gate | MPL-1.1, 1.2 | CRÍTICO — gate de decisão | ~8h |
| **Sprint 2** | AIOS Core Integration | MPL-2.1 a 2.6 | ALTO — automação memory + abstração | ~26h |
| **Sprint 3** | Cross-Project + Squad Pilot | MPL-3.1 a 3.4 | ALTO — expansão | ~24h |
| **Sprint 4** | Product Integration (opcional) | MPL-4.1 a 4.3 | ESTRATÉGICO — Corporate OS | ~40h |

**Total estimado:** 98h (~12 dias úteis se em sequência; menos se em paralelo)
**+10h vs estimativa original** — adição de MPL-2.5 (4h, MCP validation) + MPL-2.6 (6h, fork+abstração) por gaps kaizen e alternatives comparison.

---

## Stories do Sprint 1 — Validation Gate

| Story | Título | Status | Agent | Estimativa | Prioridade | Source |
|-------|--------|--------|-------|------------|------------|--------|
| MPL-1.1 | Influencers Mining POC | **Done** | @dev | S (1 dia) | P0 | POSS-03 |
| MPL-1.2 | Hooks Standalone POC | **Done** | @dev | S (4h) | P0 | POSS-01 |

**Decision Gate ao final do Sprint 1:**
- ✅ GO → Sprint 2
- ❌ NO-GO → Documentar fail em `poc-failure-analysis.md`, considerar alternativas

**Sequência:** MPL-1.1 primeiro (valida install + recall); MPL-1.2 depois (valida hooks).

---

## Stories do Sprint 2 — AIOS Core Integration

| Story | Título | Status | Agent | Estimativa | Prioridade | Source |
|-------|--------|--------|-------|------------|------------|--------|
| MPL-2.1 | Hook AIOS Production Adoption | **Done** (pendente validação sessão real) | @dev | M (4h) | P0 | POSS-01 |
| MPL-2.2 | Agent Diaries para @dev/@qa/@architect | **Done** | @dev | M (1 dia) | P1 | POSS-02 |
| MPL-2.3 | Squad Kaizen Pilot com Diaries | Draft | @dev | S (4h) | P1 | POSS-09 |
| MPL-2.4 | MEMORY.md Integration Layer | Draft | @architect | S (4h) | P1 | derivação |
| MPL-2.5 | MCP Integration Validation (29 tools) | Draft | @dev | S (4h) | P1 | gap kaizen C-1 |
| MPL-2.6 | Fork Preventivo + Memory Layer Abstraction + Migration Path Letta | **Done** | @architect + @devops | M (6h) | **P1** | gap kaizen + MPL-1.0a |

**Sequência:** MPL-2.6 PRIMEIRO (estabelece abstração que MPL-2.1+ vão usar) → MPL-2.1 → MPL-2.2 → MPL-2.3 paralelo a MPL-2.4 → MPL-2.5

**Por que MPL-2.6 vai primeiro:** Sem a camada de abstração (`memory_layer.*`), todas as outras stories vão chamar `mempalace.*` direto, criando lock-in. Inverter ordem depois custa retrabalho em todas as stories do Sprint 2.

---

## Stories do Sprint 3 — Cross-Project + Reference KBs

| Story | Título | Status | Agent | Estimativa | Prioridade | Source |
|-------|--------|--------|-------|------------|------------|--------|
| MPL-3.1 | ScalperEA Trade Journal | Draft | @dev | M (2 dias) | P1 | POSS-04 |
| MPL-3.2 | Materiais $100M Mining Batch | Draft | @dev | S (4h) | P2 | POSS-05 |
| MPL-3.3 | Cross-Project Tunnels Investigation | Draft | @architect | M (1 dia) | P3 | POSS-10 |
| MPL-3.4 | Knowledge Graph Validation | Draft | @qa | S (4h) | P2 | derivação |

---

## Stories do Sprint 4 — Product Integration (OPCIONAL)

**Gate:** só executar se decisão estratégica de seguir com Corporate OS estiver confirmada.

| Story | Título | Status | Agent | Estimativa | Prioridade | Source |
|-------|--------|--------|-------|------------|------------|--------|
| MPL-4.1 | KIA v2 Wrapper Python | Draft | @dev | L (1 sprint) | P2 | POSS-06 |
| MPL-4.2 | Oasis Outbound Wrapper Python | Draft | @dev | L (1 sprint) | P2 | POSS-07 |
| MPL-4.3 | Corporate OS Feature + Spec Update | Draft | @pm + @architect | XL (1+ sprint) | P2 | POSS-08 |

---

## Métricas de Sucesso

### Sprint 1
- POC Influencers: 8/10 queries de teste retornam resultado correto na top-3
- POC Hooks: precompact_hook executa antes de `/compact` sem corromper memory/

### Sprint 2
- AIOS hooks instalados e executando em produção (sessões reais)
- 3 agent diaries com pelo menos 5 entries cada após 1 semana
- Kaizen squad demonstrar 1 caso real de diary lookup mudando análise

### Sprint 3
- ScalperEA: 1 trade real onde lookup evitou setup historicamente perdedor
- $100M Club: query "como definir oferta" retorna trecho exato em <500ms

### Sprint 4
- Corporate OS: spec atualizado com MemPalace como feature
- Wrapper KIA: 1 conversa real onde recall semântico identificou padrão tabular não capturou

---

## Riscos do Epic

| Risco | Severidade | Mitigação |
|-------|-----------|-----------|
| Install Windows falha | ALTA | Plano B: WSL |
| Performance real <60% recall | ALTA | Sprint 1 valida; NO-GO se ruim |
| Conflito com hook AIOS existente | MÉDIA | Verificar antes de adotar |
| Projeto upstream abandonado | BAIXA-MÉDIA | Fork preventivo |
| AAAK confusion (claims antigas) | BAIXA | Ignorar AAAK; documentar |
| Production breakage (Sprint 4) | ALTA | Feature flags + staging obrigatório |

---

## Dependências do Epic

- **Internas:** ESS-2.2 (precompact hook AIOS) — verificar overlap
- **Externas:** Python 3.9+, ChromaDB, SQLite (todos provavelmente já disponíveis)
- **Decisórias:** Confirmação estratégica para Sprint 4 (Corporate OS é prioridade?)

---

## Pendências para Validação Kaizen

Antes de promover este epic de sandbox para `docs/stories/`:

- [ ] kaizen-chief: validar fit estratégico no contexto AIOS
- [ ] topology-analyst: identificar gaps na decomposição em sprints
- [ ] bottleneck-hunter: mapear potenciais bottlenecks técnicos
- [ ] capability-mapper: confirmar que stories cobrem todas as POSS-XX
- [ ] tech-radar: verificar se há alternativas melhores não consideradas
- [ ] cost-analyst: estimar custo total de implementação
- [ ] performance-tracker: definir métricas de monitoramento

**Output esperado:** `bmad/kaizen-validation-report.md` com GO/NO-GO + ajustes recomendados.

---

## Change Log

| Data | Autor | Mudança |
|------|-------|---------|
| 2026-04-08 | Claude (Sonnet 4.6) | Draft inicial em sandbox, baseado na análise de POSS-01..10 |
