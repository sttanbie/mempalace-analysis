# POC Results — MPL-2.5 MCP Integration Validation

**Data:** 2026-04-17
**Versão MemPalace:** 3.2.0
**Palace:** `~/.mempalace/palace/` (27 drawers após migração)

---

## Resumo Executivo

| Item | Resultado |
|------|-----------|
| Tool count real | **25** (EPIC dizia 29 — corrigido) |
| Embedding mismatch | **NÃO EXISTE** — ambos usam all-MiniLM-L6-v2 384-dim |
| Diary via MCP funciona | ✅ após fix de naming convention |
| Search via MCP funciona | ✅ (usa search_memories, não mp_search) |
| KG operacional | ❌ vazio — popula via `mine` com entity extraction |
| Instalação do MCP server | ✅ documentada abaixo |

---

## 1. Tool Count

**Real: 25 tools** (EPIC original dizia 29 — número incorreto baseado em versão anterior)

| Categoria | Tools |
|-----------|-------|
| Read | `tool_status`, `tool_list_wings`, `tool_list_rooms`, `tool_get_taxonomy`, `tool_search`, `tool_check_duplicate` |
| Write | `tool_add_drawer`, `tool_delete_drawer`, `tool_update_drawer`, `tool_get_drawer`, `tool_list_drawers` |
| Diary | `tool_diary_write`, `tool_diary_read` |
| Graph | `tool_traverse_graph`, `tool_find_tunnels`, `tool_graph_stats` |
| KG | `tool_kg_query`, `tool_kg_add`, `tool_kg_invalidate`, `tool_kg_timeline`, `tool_kg_stats` |
| Other | `tool_get_aaak_spec`, `tool_hook_settings`, `tool_memories_filed_away`, `tool_reconnect` |

---

## 2. Embedding Model — Sem Mismatch

**Investigação:** Ambos MCP server e `mine` (ingest) usam ChromaDB `DefaultEmbeddingFunction`
que resolve para `ONNXMiniLM_L6_V2` — modelo `all-MiniLM-L6-v2`, dimensão 384.

```python
from chromadb.utils.embedding_functions import ONNXMiniLM_L6_V2
ef = ONNXMiniLM_L6_V2()
result = ef(['test sentence'])
# Embedding dim: 384  ← confirmado
# Model: all-MiniLM-L6-v2 ← confirmado
```

**Risco do EPIC era FALSO POSITIVO.** "mpnet 768-dim" não está presente na 3.2.0.

---

## 3. Bug HIGH: Diary Wing Naming Convention

### Problema
- MCP `tool_diary_write` escreve em wing `wing_{agent}` (ex: `wing_architect`)
- `MempalaceAdapter.diary_write()` escrevia em wing `agent_{agent}` (ex: `agent_architect`)
- Resultado: entradas escritas via Python NUNCA apareciam no `tool_diary_read` do MCP

### Fix aplicado
```python
# ANTES:
wing = f"agent_{agent}"

# DEPOIS (alinhado com MCP):
wing = f"wing_{agent}"
```

### Migração
- 25 entradas migradas de `agent_*` → `wing_*`
- Entradas antigas deletadas (`agent_dev`, `agent_qa`, `agent_architect`)
- Palace final: 27 drawers (25 diários + 2 sim_session)

---

## 4. Validação dos Tools (seleção)

| Tool | Input | Output | Status |
|------|-------|--------|--------|
| `tool_status` | — | `total_drawers: 27, wings: {sim_session: 2, wing_dev: 7, wing_qa: 8, wing_architect: 10}` | ✅ |
| `tool_list_wings` | — | 4 wings listadas | ✅ |
| `tool_get_taxonomy` | — | Hierarquia wing→room→count | ✅ |
| `tool_diary_read` | `agent="architect", last_n=3` | 3 entries com timestamp + content | ✅ |
| `tool_search` | `query="memory layer abstraction"` | 2 hits com similarity scores | ✅ |
| `tool_check_duplicate` | `content="memory layer..."` | `is_duplicate: false` | ✅ |
| `tool_kg_stats` | — | `entities: 0` (KG vazio) | ✅ |

**Nota:** `tool_list_rooms('architect')` retorna empty — bug menor: não aplica prefixo `wing_` internamente. Não bloqueia nenhum uso atual.

---

## 5. tool_search: Scores Baixos (cosmético)

`tool_search` retorna similarity ≈ 0.0–0.003 para queries semanticamente próximas.

**Causa:** palace criado sem `hnsw:space=cosine` → usa L2 distance. Conversão `similarity = 1 - dist` produz score negativo/zero para docs não idênticos.

**Status:** Cosmético — resultados corretos são retornados, só o score visual está errado.
**Fix upstream:** MemPalace 3.3.0-dev muda para `hnsw:space=cosine`. Não usar dev em produção.

---

## 6. Instalação do MCP no Claude Code

```bash
# Instalar MCP server (uma vez, em qualquer sessão Claude Code)
claude mcp add mempalace -- python -m mempalace.mcp_server --palace ~/.mempalace/palace
```

Ou via `settings.local.json` do MyAIOS:
```json
{
  "mcpServers": {
    "mempalace": {
      "command": "/home/sttanbie/sandbox-mempalace/venv/bin/python",
      "args": ["-m", "mempalace.mcp_server", "--palace", "/home/sttanbie/.mempalace/palace/"]
    }
  }
}
```

**⚠️ Ainda não instalado no MyAIOS** — pendente para MPL-3.x.

---

## 7. Riscos Residuais (pós-validação)

| Risco | Status | Ação |
|-------|--------|------|
| Large room dominance | BAIXO (27 drawers, OK) | Monitorar quando >1k drawers |
| hnsw:space=cosine (similarity scores) | COSMÉTICO | Aguardar 3.3.0 estável |
| KG vazio | BAIXO (feature não usada) | Popular via mine se necessário |
| tool_list_rooms sem prefixo wing_ | BAIXO | Reportar upstream |

---

## 8. Decisão

**GO para MPL-3.x** com ressalvas:
- MCP server não instalado no Claude Code ainda (fazer em MPL-3.1)
- KG não validado com dados reais (fazer em MPL-3.4)
