# Functional Requirements — MemPalace Integration

**Versão:** 1.0 | **Data:** 2026-04-17
**Fonte:** `possibilities/POSS-01..10`, `bmad/kaizen-validation-report.md`, `bmad/github-validation-report.md`

Máximo de 20 FRs (lean, conforme padrão MyAIOS). Cada FR é uma capability, não implementação.

---

## Mining (FR-MIN)

| ID | Requisito | Critério de teste | Source |
|----|-----------|-------------------|--------|
| FR-MIN-001 | O sistema ingere arquivos de projeto (`.md`, `.py`, `.ts`, `.json`, `.yaml`, `.csv`, `.sql`) em palace local sem modificar os arquivos originais, exceto criação de `mempalace.yaml` e `entities.json` no diretório raiz | Verificar que nenhum arquivo fonte foi alterado; confirmar que `mempalace.yaml` está em `.gitignore` | POSS-03, MPL-1.1 AC3 |
| FR-MIN-002 | O sistema roteia cada arquivo ingerido para a room correta com base em folder path, filename e keywords definidas em `mempalace.yaml`; arquivos sem match vão para room `general` | Verificar distribuição de drawers por room após mine; pelo menos 50% dos arquivos curados vão para rooms específicas (não general) quando keywords estão configuradas | POSS-03, MPL-1.1 AC6 |
| FR-MIN-003 | O sistema ingere exports de conversas (Claude.ai, ChatGPT) em modo `--mode convos`, separando por sessão e preservando conteúdo verbatim | Mining de 5 exports de conversa gera rooms de diary distintas | POSS-01, MPL-1.2 |
| FR-MIN-004 | O sistema suporta re-mineração incremental: arquivos já processados sem alteração não geram drawers duplicados | Re-run de `mempalace mine` em mesmo diretório não aumenta contagem de drawers | MPL-1.1, CHANGELOG 3.2.0 |

---

## Search (FR-SRC)

| ID | Requisito | Critério de teste | Source |
|----|-----------|-------------------|--------|
| FR-SRC-001 | O sistema recupera drawers por busca semântica com ≥80% de recall na top-3 para queries em inglês sobre conteúdo minerado | Suite de 10 queries EN da MPL-1.1 AC8: ≥8/10 retornam conteúdo relevante na top-3 | POSS-03, MPL-1.1 AC8 |
| FR-SRC-002 | O sistema suporta busca com escopo por wing e room (`--wing`, `--room`) para reduzir ruído de rooms com alto volume | Query com `--room karpathy` retorna apenas drawers daquela room; tempo de resposta <5s | POSS-03, R-NEW-2 |
| FR-SRC-003 | O sistema recupera drawers por busca semântica com ≥60% de recall para queries em PT-BR | Suite de 3 queries PT-BR da MPL-1.1 AC8a: ≥2/3 retornam conteúdo relevante na top-3 | MPL-1.1 AC8a |

---

## Hooks (FR-HOK)

| ID | Requisito | Critério de teste | Source |
|----|-----------|-------------------|--------|
| FR-HOK-001 | O sistema provê hook Stop (`mempal_save_hook.sh`) que dispara a cada N mensagens humanas (padrão 15), bloqueia a saída do AI e instrui save de tópicos e decisões relevantes no palace | Após 15 mensagens em sessão real, hook dispara e log mostra `TRIGGERING SAVE` em `~/.mempalace/hook_state/hook.log` | POSS-01, MPL-1.2 |
| FR-HOK-002 | O sistema provê hook PreCompact (`mempal_precompact_hook.sh`) que dispara antes de toda execução de `/compact` e instrui save completo do contexto antes da compressão | `/compact` em sessão ativa dispara o hook antes de comprimir; log confirma disparo | POSS-01, MPL-1.2 |
| FR-HOK-003 | Ambos os hooks instalam em `settings.local.json` sem modificar o projeto ou arquivos do MyAIOS, e são ativados apenas na sessão seguinte ao install | Install documentado em `settings.local.json` com paths absolutos; nova sessão confirma hooks ativos | POSS-01, MPL-1.2 |

---

## Agents (FR-AGT)

| ID | Requisito | Critério de teste | Source |
|----|-----------|-------------------|--------|
| FR-AGT-001 | O sistema mantém diário persistente por agente (wing própria por @dev, @qa, @architect) onde cada sessão gera pelo menos 1 diary entry com decisões e aprendizados | Após 1 semana de uso, cada agente tem ≥5 diary entries verificáveis via `mempalace search` na própria wing | POSS-02, MPL-2.2 |
| FR-AGT-002 | O sistema injeta contexto de wake-up (L0+L1) em nova sessão em ≤300 tokens para a wing do projeto ativo | `mempalace wake-up --wing <projeto>` retorna contexto em <300 tokens medido por contagem de palavras / 0.75 | POSS-01, EPIC-MPL-001 |

---

## Knowledge Graph (FR-KG)

| ID | Requisito | Critério de teste | Source |
|----|-----------|-------------------|--------|
| FR-KG-001 | O sistema extrai entidades (pessoas, projetos) automaticamente durante mining e as armazena com metadados temporais no knowledge graph SQLite | Após mine do projeto piloto, SQLite contém ≥20 entities verificáveis via query direta | MPL-1.1 AC7 |
| FR-KG-002 | O sistema permite consulta ao knowledge graph por entidade via CLI ou MCP, retornando relações e janela temporal de validade | `mempalace search "<entidade>"` ou MCP tool retorna pelo menos 1 relação com valid_from/valid_to para entidade conhecida | POSS-03, MPL-3.4 |

---

## Abstraction Layer (FR-ABS)

| ID | Requisito | Critério de teste | Source |
|----|-----------|-------------------|--------|
| FR-ABS-001 | O sistema expõe interface `memory_layer.*` que abstrai chamadas ao MemPalace; todas as stories Sprint 2+ usam esta interface, nunca `mempalace.*` diretamente | Code review confirma zero imports diretos de `mempalace.*` em código produzido pós MPL-2.6 | MPL-2.6, kaizen gap C-3 |
| FR-ABS-002 | A troca do provider MemPalace por Letta requer modificação apenas em `memory_layer.*` (máximo 3 arquivos) sem alteração nos consumidores | Documentar migration path: quais arquivos mudam, quais permanecem intactos | MPL-2.6, 06-recommendation.md Plan B |
