# Migration Path — MemPalace → Letta

**Criado em:** 2026-04-17
**Contexto:** EPIC-MPL-001 · Story MPL-2.6
**Referência:** `bmad/MPL-1.0a-alternatives-comparison.md`
**Interface alvo:** `packages/memory_layer/port.py` (MemoryLayerPort)

---

## TL;DR

Migration custa ~3 dias de trabalho. Só executar se um dos triggers abaixo disparar.
Enquanto isso, `mempalace_adapter.py` está ativo e `letta_adapter.py` é stub + PoC.

---

## Triggers para executar a migration

| # | Trigger | Critério objetivo |
|---|---------|------------------|
| T1 | MemPalace abandonado | 90+ dias sem commit em `main`/`develop` E sem resposta a issues críticas |
| T2 | Security issue não resolvido | CVE ou relatório de segurança com CVSS ≥7.0 aberto há >30 dias sem patch |
| T3 | Breaking change major | v4.0.0 que quebra compatibilidade e equipe decide não atualizar |
| T4 | Performance inaceitável | Mining de ≥1.000 arquivos levando >4h em CPU produção (sem GPU) |
| T5 | Decisão estratégica | Letta oferece feature crítica que MemPalace não tem (ex: multi-agent KG) |

**Monitoramento recomendado:** checar `https://github.com/MemPalace/mempalace/commits` mensalmente.

---

## Mapping de operações (MemPalace → Letta)

| Interface | MemPalace atual | Letta equivalente | Gap |
|-----------|----------------|-------------------|-----|
| `init(palace_path)` | `os.makedirs(palace_path)` + ChromaDB init | `create_client()` + criar agent por wing | Letta não usa paths locais |
| `write(entry)` | `collection.upsert(ids, docs, metadatas)` | `client.send_message(agent_id, content)` | Letta é agent-centric, não collection-centric |
| `read(wing, query)` | `searcher.search(query, wing=wing)` | `client.get_messages(agent_id, limit=N)` | Letta sem busca semântica nativa na API básica |
| `search(query)` | `searcher.search(query)` | Letta Memory Search via `client.search_memory(agent_id, query)` | Requer Letta cloud ou plugin |
| `diary_write(agent, content)` | ChromaDB upsert no wing `agent_{agent}` | `client.send_message(diary_agent_id, content)` | Direto |
| `diary_read(agent)` | ChromaDB query no wing `agent_{agent}` | `client.get_messages(diary_agent_id, N)` | Direto |
| `health_check()` | `collection.count()` | `client.list_agents()` | Métricas diferentes |

### Gaps críticos

1. **Busca semântica:** Letta API básica não tem `search_memory`. Requer Letta Cloud ou plugin `memory_search`. Se sem cloud, alternativa: usar ChromaDB separado para índice + Letta para armazenamento.

2. **Estrutura Wings/Rooms:** Letta é agent-centric (1 agent = 1 wing). Rooms e halls viram convenções de mensagem `[room/hall] content`. Perda de estrutura hierárquica nativa.

3. **Knowledge Graph:** Letta não tem KG temporal equivalente ao MemPalace. Gap permanente — KG precisaria de solução separada (ex: SQLite manual).

4. **Local-first:** Letta Cloud envia dados para servidores Letta. Para manter local-first, usar Letta self-hosted (`docker run letta/letta:latest`).

---

## Estimativa de esforço (revalidada 2026-04-17)

| Tarefa | Esforço |
|--------|---------|
| Completar `letta_adapter.py` (todos os métodos) | 1 dia |
| Migrar dados existentes (palace → Letta agents) | 4h |
| Testes de integração end-to-end | 4h |
| Ajustar `diary_*` para nova estrutura | 2h |
| KG workaround (manter SQLite manual) | 4h |
| Smoke test em produção (AIOS real) | 2h |
| **Total** | **~3 dias** |

---

## Procedure step-by-step

### Fase 1 — Preparação (½ dia)

```bash
# 1. Instalar letta-client
pip install letta-client

# 2. Se self-hosted:
docker run -d -p 8283:8283 letta/letta:latest

# 3. Configurar env vars
export LETTA_BASE_URL=http://localhost:8283
export LETTA_API_KEY=  # deixar vazio para local

# 4. Validar conexão
python3 -c "from letta import create_client; c=create_client(); print('OK', c.list_agents())"
```

### Fase 2 — Completar letta_adapter.py (1 dia)

Implementar métodos `search`, `diary_write`, `diary_read`, `health_check` usando a API Letta.
Ver `adapters/letta_adapter.py` — estrutura já está; remover NotImplementedError e implementar.

### Fase 3 — Migrar dados (½ dia)

```python
# Script de migração: palace → Letta agents
from memory_layer.adapters.mempalace_adapter import MempalaceAdapter
from memory_layer.adapters.letta_adapter import LettaAdapter

source = MempalaceAdapter()
source.init("~/palace-v2")

target = LettaAdapter()
target.init("")  # Letta não usa path

# Buscar todos os drawers por wing
for wing in ["influencers_ai_tech", "myproject", ...]:
    entries = source.search("", wings=[wing], top_k=9999)
    for entry in entries:
        target.write(entry)
```

### Fase 4 — Switch provider (5 min)

```bash
# settings.local.json ou .env do projeto:
export MEMORY_LAYER_PROVIDER=letta
```

Zero mudanças no código consumidor. Interface é idêntica.

### Fase 5 — Validação (2h)

```bash
# Rodar suite de testes com Letta como provider
MEMORY_LAYER_PROVIDER=letta \
LETTA_BASE_URL=http://localhost:8283 \
pytest packages/memory_layer/tests/ -v
```

---

## Plano de rollback

Se Letta migration falhar em qualquer fase:

```bash
# Reverter em 30 segundos
export MEMORY_LAYER_PROVIDER=mempalace
# Dados do palace MemPalace estão intactos — nunca foram deletados
```

**O palace MemPalace NUNCA deve ser deletado durante a migration.** Manter como backup até validação completa em produção por pelo menos 1 semana.

---

## Estado atual do letta_adapter

| Método | Status | Notas |
|--------|--------|-------|
| `init()` | ✅ Implementado | Requer letta-client instalado |
| `write()` | ✅ PoC funcional | Send message ao agent do wing |
| `read()` | ✅ PoC funcional | Get messages do agent do wing |
| `search()` | ❌ Stub | NotImplementedError — requer Letta Cloud ou workaround |
| `diary_write()` | ❌ Stub | NotImplementedError |
| `diary_read()` | ❌ Stub | NotImplementedError |
| `health_check()` | ✅ Implementado | list_agents() |
