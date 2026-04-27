# POSS-06 — Wrapper Python KIA v2 (Lead Memory)

## O que é

Wrapper Python que integra MemPalace ao worker do KIA v2, dando ao agente memória persistente por lead/cliente. Cada lead vira uma wing, com hall_facts (BANT, pain points, budget) e hall_events (toques de conversa, objeções).

## Por que faz sentido

KIA v2 hoje:
- Cada conversa começa praticamente do zero
- Contexto do lead vive em PostgreSQL (estruturado) mas sem semantic recall
- Padrões de objeção/conversão se perdem entre leads

Com MemPalace:
- Wing por lead com histórico semântico
- Wing compartilhada `revops_playbooks` com SPIN, BANT, GTM (referência cruzada)
- Diary `sdr_patterns` que aprende com 100+ conversas

## Como funcionaria

```python
# kia/agents/memory_layer.py
from mempalace.searcher import search_memories
from mempalace.writer import write_memory

class LeadMemory:
    def __init__(self, lead_id):
        self.wing = f"lead_{lead_id}"

    def remember(self, content, hall="events"):
        write_memory(
            wing=self.wing,
            hall=hall,
            content=content
        )

    def recall(self, query, top_k=5):
        return search_memories(
            query=query,
            wing=self.wing,
            top_k=top_k
        )

# Uso no agente
lead_mem = LeadMemory(lead_id=42)
context = lead_mem.recall("budget orçamento timeline")
# → Top 5 fatos do lead sobre budget/timeline
```

## Acceptance criteria (rascunho)

- [ ] AC1: Wrapper `kia/agents/memory_layer.py` criado
- [ ] AC2: Integração com worker async existente sem breaking changes
- [ ] AC3: Wing por lead criada na primeira mensagem
- [ ] AC4: Hall_facts populado automaticamente quando agente identifica BANT/pain
- [ ] AC5: Recall semântico funciona em PT-BR
- [ ] AC6: Wing compartilhada `revops_playbooks` com SPIN/BANT/GTM importada
- [ ] AC7: Diary `sdr_patterns` recebe 1 entry por conversa fechada
- [ ] AC8: Performance: recall <500ms por query
- [ ] AC9: Persistência sobrevive a restart do worker
- [ ] AC10: Não substitui PostgreSQL (mantém ambos como camadas complementares)

## Esforço

L — 1 sprint (1 semana, incluindo testes em staging)

## Dependências

- POSS-01, POSS-02 e POSS-03 validados
- KIA v2 worker em ambiente de staging
- Permissão de @devops para alterar worker production
- ChromaDB compatível com Python async (verificar)

## Riscos específicos

| Risco | Mitigação |
|-------|-----------|
| Production breakage | Deploy em staging primeiro; feature flag para enable/disable |
| Latência adicional no worker | Async write; cache warm para queries comuns |
| Race condition entre workers escrevendo no mesmo wing | Atomic Task Checkout (já existe na rule) |
| Conflito com PostgreSQL existente | NÃO substituir; complementar (PostgreSQL = source of truth) |
| Tokens consumidos no recall pesam custo | Limitar top_k=5; cap em 500 tokens por query |

## Decisão

**Recomendação:** P2 — só após POSS-01/02/03/04 validados. Production touch requer alta confiança.

**Critério de GO:** demonstrar 1 conversa real onde recall semântico identificou padrão de lead que conversão tabular não capturou.
