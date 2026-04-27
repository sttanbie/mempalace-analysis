# PRD — MemPalace Integration: Persistent Memory Layer (Sttan Ecosystem)

**Versão:** 1.0 | **Data:** 2026-04-17 | **Status:** Draft — aguarda BMAD Validate PRD
**Owner:** @pm (Morgan) | **Architect:** @architect (Aria)
**Epic raiz:** `bmad/EPIC-MPL-001.md`
**Traceability:** `possibilities/POSS-01..10` → este PRD → EPIC-MPL-001 → stories MPL-*

---

## Executive Summary

O ecossistema Sttan perde contexto entre sessões de AI. Cada nova sessão de Claude/Codex começa sem memória do que foi decidido, construído ou aprendido anteriormente — forçando re-explicação manual, re-descoberta de padrões já vistos e retrabalho evitável.

MemPalace resolve isso com memória local persistente: armazena conversas e documentos verbatim em ChromaDB + SQLite, recupera por busca semântica, e se integra via hooks nativos no Claude Code e 29 MCP tools. Zero API calls. Dados nunca saem da máquina.

**Visão:** cada projeto Sttan tem memória persistente cross-session. Cada agente AIOS acumula expertise em diários. O Corporate Multi-Agent OS oferece "memória local-first" como diferencial competitivo.

**Usuários-alvo:** Sttan (arquiteto/dev principal) + agentes AIOS (@dev Dex, @qa Quinn, @architect Aria, @pm Morgan).

**Diferencial vs alternativas avaliadas:** hooks Claude Code nativos + 29 MCP tools + knowledge graph temporal + hierarquia Wings/Rooms + local-first zero API. Letta (Plan B documentado) tem mais maturidade mas exige 3 dias de wrappers vs 1 dia MemPalace. Mem0 descartado por exigir LLM externo obrigatório.

---

## Success Criteria

| ID | Critério | Métrica | Método de verificação |
|----|----------|---------|----------------------|
| SC-01 | Recall semântico funcional em PT-BR e EN | ≥80% das queries retornam resultado relevante na top-3 | Suite de 13 queries (MPL-1.1 AC8) |
| SC-02 | Install Windows nativo sem hacks | Instala em <30 min, sem build tools externos | MPL-1.1 AC2 |
| SC-03 | Hooks salvam contexto automaticamente | Hook Stop dispara a cada 15 msgs; PreCompact dispara antes de `/compact` | MPL-1.2 ACs |
| SC-04 | Mining não corrompe dados originais | Zero modificações nos arquivos fonte (exceto `mempalace.yaml` e `entities.json` auto-gitignored) | MPL-1.1 AC verificação manual |
| SC-05 | Knowledge graph operacional | ≥20 entities extraídas do projeto piloto | MPL-1.1 AC7 |
| SC-06 | Performance de mining aceitável | Mining de ≤50 arquivos conclui em <30 min em CPU (sem GPU) | MPL-1.5 |
| SC-07 | Abstraction layer protege contra lock-in | Troca de provider (ex: MemPalace → Letta) requer alteração apenas em `memory_layer.*`, não nos consumidores | MPL-2.6 |
| SC-08 | Hooks funcionais no MyAIOS produção | Pelo menos 1 semana de sessões reais com saves automáticos sem falhas | MPL-2.1 |

---

## Product Scope

### MVP — Sprint 1+2 (Validation + AIOS Core)

- Mining de projetos existentes (`.md`, `.py`, `.ts`, `.json`)
- Busca semântica via CLI (`mempalace search`)
- Hooks automáticos (Stop + PreCompact) no MyAIOS
- Abstraction layer `memory_layer.*` para isolamento de provider
- Agent diaries para @dev, @qa, @architect

### Growth — Sprint 3 (Cross-Project)

- Trade journal ScalperEA com lookup semântico
- Mining batch Materiais $100M Club (PDFs → KB pesquisável)
- Cross-project tunnels investigados

### Vision — Sprint 4 (Opcional, gate estratégico)

- Corporate Multi-Agent OS com MemPalace como feature de produto
- Wrappers Python para KIA v2 e Oasis Outbound

---

## User Journeys

### UJ-01 — Arquiteto retoma contexto de sessão anterior

1. Nova sessão Claude Code iniciada
2. Hook PreCompact salvou contexto na sessão anterior
3. `mempalace wake-up` injeta L0+L1 no contexto (identidade + essencial)
4. Arquiteto pergunta sobre decisão tomada 3 sessões atrás
5. Claude busca via MCP tool `mempalace_search`; retorna drawer verbatim com a decisão

### UJ-02 — Agente @dev minera novo projeto

1. Projeto novo criado em `D:/Projetos/`
2. `mempalace init <dir>` detecta entidades e gera `mempalace.yaml` com rooms
3. Dev edita rooms para refletir estrutura do projeto
4. `mempalace mine <dir>` processa todos arquivos e preenche palace
5. Wing do projeto disponível para busca cruzada

### UJ-03 — Hook salva automaticamente durante sessão

1. Usuário e Claude trabalham por 15 mensagens
2. Hook Stop dispara, bloqueia saída do AI
3. AI salva tópicos, decisões e código relevante no palace
4. Próxima sessão recupera via wake-up sem reexplicação

### UJ-04 — @architect evita decisão repetida

1. Discussão sobre arquitetura de autenticação
2. Agente consulta diary próprio via `mempalace_search`
3. Encontra drawer de sessão de 2 semanas atrás: "JWT descartado — expiry não funciona com nossa arquitetura offline"
4. Decisão não é refeita; contexto recuperado em <5 segundos

---

## Functional Requirements

Ver detalhamento: `functional.md`

**Resumo dos grupos:**

| Grupo | FRs | Escopo |
|-------|-----|--------|
| Mining | FR-MIN-001..004 | Ingestão de arquivos e conversas |
| Search | FR-SRC-001..003 | Busca semântica e por escopo |
| Hooks | FR-HOK-001..003 | Integração Claude Code |
| Agents | FR-AGT-001..002 | Diários e wake-up |
| Knowledge Graph | FR-KG-001..002 | Entidades e relações temporais |
| Abstraction | FR-ABS-001..002 | Isolation layer |

---

## Non-Functional Requirements

Ver detalhamento: `non-functional.md`

**Resumo dos grupos:**

| Grupo | NFRs | Escopo |
|-------|------|--------|
| Performance | NFR-PER-001..003 | Budgets de tempo |
| Privacidade | NFR-PRV-001..002 | Local-first, zero telemetry |
| Compatibilidade | NFR-CPT-001..002 | Windows + WSL |
| Manutenibilidade | NFR-MNT-001..002 | Abstraction + migration path |

---

## Constraints

Ver detalhamento: `constraints.md`

---

## Traceability Matrix (resumida)

| FR | User Journey | Story |
|----|-------------|-------|
| FR-MIN-001..004 | UJ-02 | MPL-1.1, MPL-3.2 |
| FR-SRC-001..003 | UJ-01, UJ-04 | MPL-1.1, MPL-2.5 |
| FR-HOK-001..003 | UJ-03 | MPL-1.2, MPL-2.1 |
| FR-AGT-001..002 | UJ-04 | MPL-2.2, MPL-2.3 |
| FR-KG-001..002 | UJ-01 | MPL-1.1 AC7, MPL-3.4 |
| FR-ABS-001..002 | todos | MPL-2.6 |

---

## Pending Validation

Este PRD deve passar pelo workflow `bmad-validate-prd` antes de ser considerado pronto.

Gaps kaizen pendentes que impactam o PRD:
- **P-2:** Baseline de tempo de busca manual não capturada — SC-01 e SC-06 carecem de delta mensurável
- **C-2:** Story MPL-3.5 (benchmark real) não criada — SC-06 sem método de verificação formal
