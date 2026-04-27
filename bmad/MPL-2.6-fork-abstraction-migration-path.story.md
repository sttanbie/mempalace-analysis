# MPL-2.6 — Fork Preventivo + Memory Layer Abstraction + Migration Path Letta

**Epic:** EPIC-MPL-001
**Status:** Draft (sandbox)
**Criado por:** @sm (River) — rascunho Claude
**Prioridade:** P0
**Estimativa:** M (6h)
**Executor:** @architect (Aria) + @devops (Gage)
**Quality Gate:** @qa (Quinn)
**Source:** `MPL-1.0a-alternatives-comparison.md` + gap kaizen "Single author risk"
**Depends On:** MPL-1.1, MPL-1.2 (POCs validados)
**Blocks:** MPL-2.1, MPL-2.2, MPL-2.3, MPL-2.4 (todas as stories Sprint 2)

---

## Story

Como **arquiteto do ecossistema Sttan**,
quero **mitigar o risco de single author do MemPalace via fork preventivo + camada de abstração de memory layer + migration path documentado para Letta**,
para que **se o projeto upstream MemPalace for abandonado, possamos continuar operando sem reescrever todo o código que depende dele**.

## Contexto Técnico

### Por que esta story existe

Análise comparativa em `MPL-1.0a-alternatives-comparison.md` confirmou:
- MemPalace tem **single author** (risco MÉDIO de abandono)
- Letta é a única alternativa real (Plan B), mas custa ~3 dias de wrappers para adotar
- Mem0 está descartado (requer LLM externo)

Sem esta story, todas as outras do Sprint 2 vão chamar `mempalace.*` direto. Se MemPalace for abandonado em 6 meses, **migração custa semanas** porque o lock-in é total.

Com esta story, criamos uma **camada de abstração** (`memory_layer.*`) que internamente chama MemPalace **hoje** mas pode ser swapado para Letta **amanhã** sem reescrever o código consumidor.

### Princípio Hexagonal Architecture / Ports & Adapters

```
┌─────────────────────────────────┐
│  AIOS code / agentes / squads   │  ← consumidores
└──────────────┬──────────────────┘
               │ chama
               ▼
┌─────────────────────────────────┐
│  memory_layer (port/interface)  │  ← contrato estável
└──────────────┬──────────────────┘
               │ implementação atual
               ▼
┌─────────────────────────────────┐
│  mempalace_adapter (provider)   │  ← swapável
└─────────────────────────────────┘
```

Se MemPalace abandonar:
```
┌─────────────────────────────────┐
│  memory_layer (port/interface)  │  ← contrato MANTIDO
└──────────────┬──────────────────┘
               │ implementação NOVA
               ▼
┌─────────────────────────────────┐
│  letta_adapter (provider)       │  ← swap, código consumidor não muda
└─────────────────────────────────┘
```

### Inputs

- POC validado em MPL-1.1 (precisa saber que MemPalace funciona)
- Hooks validados em MPL-1.2 (precisa saber escopo de uso)
- Comparison em MPL-1.0a (Letta como Plan B documentado)

## Acceptance Criteria

### Parte A — Fork preventivo

- [ ] **AC1:** Fork criado em `github.com/sttan/mempalace-fork` (ou repo local privado se preferir)
- [ ] **AC2:** Branch `sttan-main` criado para isolar customizações futuras de upstream
- [ ] **AC3:** README do fork explica: por que existe (risco upstream), como sincronizar com upstream, política de contribuir upstream vs manter local
- [ ] **AC4:** @devops adiciona o fork como remote secundário do projeto se for usado como dependência git

### Parte B — Memory Layer Abstraction

- [ ] **AC5:** Módulo `D:/Projetos/MyAIOS/packages/memory-layer/` criado (ou path equivalente)
- [ ] **AC6:** Interface (port) define no mínimo as operações:
  - `init(palace_path)`
  - `write(wing, room, hall, content, entities=None)`
  - `read(wing, query, top_k=5)`
  - `search(query, wings=None, top_k=10)`
  - `diary_write(agent, content)`
  - `diary_read(agent, last_n=10)`
  - `health_check()`
- [ ] **AC7:** Adapter `mempalace_adapter` implementa a interface chamando `mempalace.*` por baixo
- [ ] **AC8:** Stub `letta_adapter` existe (pode ser TODO/NotImplementedError) para garantir que a interface é implementável por outro provider
- [ ] **AC9:** Configuração via env var ou config file: `MEMORY_LAYER_PROVIDER=mempalace|letta`
- [ ] **AC10:** Pelo menos 2 testes unitários por método (mempalace ok + letta NotImplementedError esperado)
- [ ] **AC11:** Nenhum código fora de `packages/memory-layer/` chama `mempalace.*` direto — sempre via `memory_layer.*`
- [ ] **AC12:** Lint/typecheck passam

### Parte C — Migration Path Letta

- [ ] **AC13:** Documento `D:/Projetos/03 Sandbox/mempalace-analysis/migration-path-letta.md` criado contendo:
  - Mapping de cada operação da interface para Letta equivalente
  - Estimativa de esforço de migração (revalidar hoje: ~3 dias)
  - Triggers que disparariam migration (ex: 90 dias sem commit upstream, security issue não resolvido, breaking change)
  - Procedure step-by-step de migração
  - Plano de rollback se Letta migration falhar
- [ ] **AC14:** Pelo menos 1 método da interface tem prova de conceito real chamando Letta API (não só TODO) — escolher o método mais simples (ex: `write` + `read`)
- [ ] **AC15:** Documentação referencia `MPL-1.0a-alternatives-comparison.md`

## Scope

### IN
- Fork do MemPalace (Parte A)
- Camada de abstração `memory_layer` (Parte B)
- Adapter MemPalace funcional + adapter Letta stub
- Migration path documentado (Parte C)
- Pelo menos 1 método Letta funcionando como prova de conceito

### OUT
- Migração completa para Letta (só se trigger disparar)
- Reescrita de stories anteriores do AIOS para usar memory_layer (será feita progressivamente nas próximas)
- Implementação completa do letta_adapter (apenas stub + 1 método PoC)
- CI/CD para sincronização automática com upstream

## Riscos

| Risco | Severidade | Mitigação |
|-------|-----------|-----------|
| Camada de abstração custa mais que valor (overengineering) | MÉDIA | Cap em 6h; se exceder, simplificar interface ou aceitar lock-in parcial |
| Interface inicial não cobre tudo, retrabalho depois | MÉDIA | Começar mínima (operações que MPL-2.1..2.4 precisam); evoluir conforme necessário |
| Letta API incompatível com algumas operações (ex: knowledge graph) | ALTA | Documentar gaps em migration-path; aceitar que migration seria parcial, não 1:1 |
| Fork fica desatualizado vs upstream | BAIXA | Sync trimestral via @devops; versão pinada no projeto |
| @devops bloqueado por outra fila | MÉDIA | Parte A pode ser feita pelo @architect com fork local; @devops aprova |

## File List

- `D:/Projetos/MyAIOS/packages/memory-layer/__init__.py` (novo)
- `D:/Projetos/MyAIOS/packages/memory-layer/port.py` (novo) — interface
- `D:/Projetos/MyAIOS/packages/memory-layer/adapters/mempalace_adapter.py` (novo)
- `D:/Projetos/MyAIOS/packages/memory-layer/adapters/letta_adapter.py` (novo, mostly stub)
- `D:/Projetos/MyAIOS/packages/memory-layer/tests/test_port.py` (novo)
- `D:/Projetos/MyAIOS/packages/memory-layer/README.md` (novo)
- `D:/Projetos/03 Sandbox/mempalace-analysis/migration-path-letta.md` (novo)
- Fork: `github.com/sttan/mempalace-fork` (externo) ou `D:/Projetos/MyAIOS/vendor/mempalace-fork/` (local)

## Dev Notes

### Outline da interface (`port.py`)

```python
from typing import Protocol, Optional
from dataclasses import dataclass

@dataclass
class MemoryEntry:
    wing: str
    room: str
    hall: str
    content: str
    entities: Optional[list] = None
    timestamp: Optional[str] = None

class MemoryLayerPort(Protocol):
    def init(self, palace_path: str) -> None: ...
    def write(self, entry: MemoryEntry) -> str: ...
    def read(self, wing: str, query: str, top_k: int = 5) -> list[MemoryEntry]: ...
    def search(self, query: str, wings: Optional[list[str]] = None, top_k: int = 10) -> list[MemoryEntry]: ...
    def diary_write(self, agent: str, content: str) -> None: ...
    def diary_read(self, agent: str, last_n: int = 10) -> list[str]: ...
    def health_check(self) -> dict: ...
```

### Adapter pattern

```python
# adapters/mempalace_adapter.py
import mempalace
from ..port import MemoryLayerPort, MemoryEntry

class MempalaceAdapter:
    def __init__(self):
        self._client = None

    def init(self, palace_path: str) -> None:
        self._client = mempalace.Palace(palace_path)

    def write(self, entry: MemoryEntry) -> str:
        return self._client.write(
            wing=entry.wing,
            room=entry.room,
            hall=entry.hall,
            content=entry.content,
        )
    # ...
```

```python
# adapters/letta_adapter.py
class LettaAdapter:
    def __init__(self):
        raise NotImplementedError(
            "Letta adapter is a stub. See migration-path-letta.md for activation."
        )
```

### Anti-patterns a evitar

| ❌ Não fazer | ✅ Fazer |
|--------------|---------|
| `from mempalace import Palace` em código de aplicação | `from memory_layer import get_provider` |
| Interface com 20 métodos especulativos | Começar com 7 métodos do MPL-2.1..2.4, evoluir |
| Adapter Letta 100% completo agora | Stub + 1 método PoC; resto sob demanda |
| Fork modifica código upstream sem rastreamento | Branch isolada `sttan-main`; commits documentados |

### Anti-Rationalization

| Desculpa | Realidade |
|----------|-----------|
| "Vou pular abstração, MemPalace nunca vai morrer" | Single author + AAAK confusion já são red flags. Custo de abstração agora (6h) vs custo de migration sem ela depois (semanas). |
| "Interface vai engessar evolução" | Interface mínima é fácil de evoluir aditivamente. Lock-in é difícil de remover. |
| "Letta stub não tem valor, é só TODO" | Stub PROVA que a interface é implementável por outro provider. Sem stub, não temos garantia. |
| "Fork é overhead" | Fork sem mudanças custa zero. Fork existente quando precisa custa zero. Fork criado em emergência custa horas. |

## QA Criteria

@qa deve verificar:
1. Nenhum import direto `mempalace` fora de `packages/memory-layer/`
2. Interface tem todos os 7 métodos
3. Adapter MemPalace funciona com método `health_check`
4. Adapter Letta levanta NotImplementedError com mensagem clara
5. PoC Letta para 1 método (write+read) funciona
6. Migration path documentado tem todos os triggers de quando migrar
7. Fork existe e é acessível
8. Tempo gasto ≤6h (cap rígido)
