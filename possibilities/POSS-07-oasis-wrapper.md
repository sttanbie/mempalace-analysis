# POSS-07 — Wrapper Python Oasis Outbound (Campaign Learning)

## O que é

Wrapper Python que integra MemPalace ao Oasis Outbound, criando entity graph de:
- Médico × CRM × especialidade × taxa de resposta
- Campaign × segmento × melhor horário × melhor template

## Por que faz sentido

Oasis hoje:
- Enrichment de leads é stateless
- Padrões de conversão por especialidade não acumulam
- Cada campanha começa do zero em termos de aprendizado

Com MemPalace:
- Entity graph captura relacionamentos
- Wing por campanha → hall_events (cada envio + resultado)
- Diary `enrichment_patterns` acumula heurísticas

## Como funcionaria

```python
# oasis/services/memory_layer.py
class CampaignMemory:
    def __init__(self, campaign_id):
        self.wing = f"campaign_{campaign_id}"

    def log_send(self, lead_data, template, result):
        write_memory(
            wing=self.wing,
            hall="events",
            entities=[
                ("lead", lead_data["crm"]),
                ("specialty", lead_data["especialidade"]),
                ("template", template["id"]),
                ("result", result),
            ]
        )

    def best_template_for(self, specialty):
        # Query entity graph
        return query_graph(
            wing=self.wing,
            from_entity=("specialty", specialty),
            via="responded_to",
            order_by="response_rate"
        )
```

## Acceptance criteria (rascunho)

- [ ] AC1: Wrapper `oasis/services/memory_layer.py` criado
- [ ] AC2: Integração com APScheduler atual sem breaking changes
- [ ] AC3: Compatível com Atomic Task Checkout (lock pattern já existente)
- [ ] AC4: Entity graph populado a cada envio
- [ ] AC5: Query "best template for cardiologia" retorna ranking
- [ ] AC6: Diary `enrichment_patterns` recebe 1 entry por enrichment
- [ ] AC7: Persistência sobrevive a restart
- [ ] AC8: NÃO substitui PostgreSQL (camadas complementares)

## Esforço

L — 1 sprint

## Dependências

- POSS-06 validado (mesmo padrão de wrapper)
- Oasis em staging
- Permissão @devops

## Riscos específicos

| Risco | Mitigação |
|-------|-----------|
| Lock SQLite vs APScheduler concurrent writes | Atomic Task Checkout já protege |
| Volume de eventos pode ser alto | Batch writes; flush a cada 100 eventos |
| Production breakage | Feature flag |

## Decisão

**Recomendação:** P2 — após POSS-06 validar o padrão.

**Importante:** Oasis tem dor menor de memória que KIA. Esta possibilidade é "nice to have", não "need to have".
