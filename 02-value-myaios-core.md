# 02 — Valor para MyAIOS Core (Framework)

## Componentes MemPalace × Dores Atuais do AIOS

| Componente MemPalace | Dor atual no AIOS | Valor |
|---|---|---|
| `precompact_hook` | `/compact` é manual, depende do usuário lembrar; perde contexto em sessões longas | **CRÍTICO** — automatiza fase 1 do `session-memory-protocol.md` |
| `save_hook` (a cada 15 msgs) | Session-log é append manual ao fim da sessão | **ALTO** — captura decisões em tempo real |
| Agent diaries | `@dev`, `@qa`, `@architect` esquecem padrões entre sessões | **ALTO** — memória cross-session por agente |
| MCP `mempalace_search` | Recall via leitura de MEMORY.md + arquivos manuais | **MÉDIO** — acelera recall sem quebrar fluxo atual |
| Knowledge graph SQLite | Relações entre stories/decisions hoje são implícitas | **MÉDIO** — dependencies entre decisões arquiteturais |
| Wings hierárquicas | Memory atual é flat (`memory/*.md`) | **BAIXO** — o setup atual já funciona |

## Conflito crítico a resolver

O AIOS já tem memory em `C:/Users/.../memory/MEMORY.md` + topic files organizados por `session-memory-protocol.md`. MemPalace usaria `~/.mempalace/palace/`.

**Opções:**

| Opção | Descrição | Risco | Recomendação |
|-------|-----------|-------|--------------|
| (a) Substituir | Migrar memory/ atual para Palace | ALTO — perde convenção + session-log | ❌ |
| (b) Complementar | MemPalace = captura automática; MEMORY.md = curado pelo humano | BAIXO | ✅ |
| (c) Ignorar | Não adotar | BAIXO mas perde valor | ❌ |

**Recomendado: (b) — camadas complementares:**

```
Camada 1 (automática)    — MemPalace
  ├── save_hook captura decisões durante sessão
  ├── precompact_hook salva tudo antes de perder contexto
  └── agent diaries acumulam padrões por agente

Camada 2 (curada, humana) — MEMORY.md + topic files
  ├── Índice curado semanalmente pelo usuário
  ├── Decisões estratégicas
  └── Feedback e project state
```

## Impacto por dimensão de scoring ESS

Referenciando o scoring do `EPIC-ESS-001.md`:

| Dimensão | Score atual | Impacto potencial com MemPalace |
|----------|-------------|--------------------------------|
| **4. Memory & Learning** | 82/100 (pós-ESS) | +10 → 92/100 (automação + recall semântico) |
| **5. Knowledge Compilation** | 78/100 (pós-ESS) | +8 → 86/100 (knowledge graph temporal) |
| **7. Cross-Project Intelligence** | 65/100 (pós-ESS) | +15 → 80/100 (tunnels cross-wing resolvem isolamento) |

**Média ponderada projetada:** 83 → **~88/100**

## Bloqueadores técnicos a verificar antes de adotar

1. **Python 3.9+** já existe no ambiente Windows? (sim, assumido — requirements.txt do AIOS usa Python)
2. **ChromaDB install** funciona no Windows nativo ou precisa WSL?
3. **SQLite** — trivial, sempre disponível
4. **Conflito com mcpvault** — ambos são filesystem-based mas em camadas diferentes (mcpvault = vault pessoal; MemPalace = semantic + graph)
5. **Performance** — 19 MCP tools adicionam latência? Testar antes de instalar no AIOS principal

## Pontos fortes para o AIOS

- ✅ **CLI-first** — alinha com Constitution Art. I
- ✅ **Zero API cost** — alinha com Art. V (Quality First, sem dependência externa)
- ✅ **MIT** — sem bloqueio legal
- ✅ **Story-driven** compatível — stories podem ser wings; status vai como hall_events
- ✅ **Local-first** — nenhum dado sai da máquina

## Pontos de atenção

- ⚠️ **AAAK ignorado** — só adotar raw mode
- ⚠️ **Plugin marketplace install requer approval** — precisa @devops
- ⚠️ **Precompact hook já existe parcialmente** (ESS-2.2 feito) — verificar overlap antes de adotar
- ⚠️ **mempalace init é destrutivo em ~/.mempalace** — testar em sandbox, não no home principal
