# Prompt de Continuação — mempalace-analysis

**Sessão encerrada em:** 2026-04-17
**Status:** EPIC-MPL-001 Done — todos os sprints concluídos
**Próxima tarefa:** Staging KIA v2 + hookear Oasis (requer @devops)

---

## Estado final — EPIC-MPL-001 Completo

| Story | Status |
|-------|--------|
| MPL-1.1 Mining POC | ✅ Done |
| MPL-1.2 Hooks POC | ✅ Done |
| MPL-2.1 Hook AIOS Production | ✅ Done — hook validado (15 exchanges trigger, silent mine) |
| MPL-2.2 Agent Diaries | ✅ Done — 15 entries, 3 agentes |
| MPL-2.3 Kaizen Pilot | ✅ Done — diary injection + pilot report |
| MPL-2.4 MEMORY.md Integration | ✅ Done — memory_bridge.py |
| MPL-2.5 MCP Validation | ✅ Done — 25 tools, diary fix wing_* |
| MPL-2.6 Fork + Abstraction | ✅ Done — memory_layer package |
| MPL-3.1 ScalperEA Journal | ✅ Done — 415 trades, SELL edge 0.444R |
| MPL-3.2 $100M Mining | ✅ Done — 967 drawers, 6/6 queries |
| MPL-3.3 Tunnels | ✅ Done — intra-palace, single-palace architecture |
| MPL-3.4 KG Validation | ✅ Done — manual-only em 3.2.0 |
| MPL-4.1 KIA v2 Lead Memory | ✅ Done — palace_layer.py + actions.py patch |
| MPL-4.2 Oasis Campaign | ✅ Done — mempalace_service.py + cadence_orchestrator hook |
| MPL-4.3 Corporate OS | ✅ Done — spec + POC 3 tunnels |

## Estado de testes

| Projeto | Arquivo | Resultado |
|---------|---------|-----------|
| KIA v2 | `tests/test_palace_layer.py` | 5/5 ✅ (1 skipped — requer deps KIA) |
| Oasis | `tests/test_mempalace_service.py` | 5/5 ✅ |
| MyAIOS memory_layer | `packages/memory_layer/tests/` | 25/25 ✅ |

## Para ativar em produção (única mudança)

```bash
# kia-v2/.env
MEMPALACE_ENABLED=true    # era false

# oasis-outbound/backend/.env (criar de .env.example)
MEMPALACE_ENABLED=true
MEMPALACE_OASIS_PALACE=~/.mempalace/palace-oasis
```

Hooks do Oasis já estão no código (`cadence_orchestrator.py`). Nenhuma outra mudança necessária.

## Regra obrigatória

```python
# Todo código AIOS usa:
from memory_layer import get_provider, MemoryEntry
mem = get_provider()
# Diary usa wing_{agent} (não agent_{agent})
```

## Palaces

| Palace | Path | Drawers |
|--------|------|---------|
| Produção | `~/.mempalace/palace/` | 30 |
| ScalperEA | `~/sandbox-mempalace/palace-scalper/` | 65 |
| $100M Club | `~/sandbox-mempalace/palace-100m/` | 967 |
| Corporate OS | `~/sandbox-mempalace/palace-corporate-os/` | 15 |
| KIA test | `~/sandbox-mempalace/palace-kia-test/` | 4 |

## Leia primeiro

1. `docs/HANDOFF.md`
2. `MyAIOS/CHANGELOG.md`
3. `MyAIOS/packages/memory_layer/` — package principal
