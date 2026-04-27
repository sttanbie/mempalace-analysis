# POSS-08 — Feature MemPalace no Corporate Multi-Agent OS

## O que é

Integrar MemPalace como **feature core** do produto Corporate Multi-Agent OS (`docs/concepts/corporate-multi-agent-os.md`), oferecendo aos clientes corporativos:

- Memória persistente por squad
- Knowledge graph de decisões organizacionais
- Diários por agente especialista
- **Local-first** — dados nunca saem da infraestrutura do cliente

## Por que faz sentido

**Diferencial competitivo direto vs SaaS concorrentes:**

| Concorrente | Nosso diferencial |
|-------------|-------------------|
| Glean, Mem.ai, Notion AI | Local, zero API cost, dados não saem |
| LangChain memory | Hierárquico (wings), não flat |
| Custom in-house | Pronto, MIT, mantido externamente |

**Value proposition para o cliente:**
> "Sua organização tem 6 squads. Cada squad acumula memória persistente sobre seu domínio. O CTO Agent vê o knowledge graph completo. Nada disso é enviado para OpenAI ou Anthropic. Tudo roda na sua infraestrutura."

## Como funcionaria

### Arquitetura

```
Cliente Corporate OS
  └── ./palace/
      ├── wing_engineering   (squad eng)
      ├── wing_marketing     (squad mkt)
      ├── wing_sales         (squad vendas)
      ├── wing_ops           (squad ops)
      ├── wing_finance       (squad fin)
      ├── wing_hr            (squad rh)
      └── wing_ceo           (CTO Agent crossroads)
          └── diary: decisões organizacionais
```

### Tunnels cross-squad

- `engineering.tech_debt` ↔ `finance.budget` (impacto financeiro de tech debt)
- `marketing.campaign` ↔ `sales.pipeline` (atribuição)
- `hr.hiring` ↔ `engineering.capacity` (planejamento)

### CTO Agent Wing

O CTO Agent tem wing especial que **observa** as outras 6 wings via tunnels e consolida:
- Decisões trimestrais
- Cross-squad dependencies
- Estratégia organizacional

## Acceptance criteria (rascunho)

- [ ] AC1: Spec do produto Corporate OS atualizado com MemPalace como feature
- [ ] AC2: POC com 6 wings + CTO wing demonstrável
- [ ] AC3: Tunnel cross-squad funciona em pelo menos 2 pares
- [ ] AC4: Diário do CTO Agent acumula decisões entre sessões
- [ ] AC5: Demonstrar 1 caso onde tunnel revelou insight cross-squad
- [ ] AC6: Performance aceitável com 10k+ documentos por wing
- [ ] AC7: Backup/restore documentado para cliente
- [ ] AC8: License compliance: MIT do MemPalace compatível com modelo comercial Corporate OS
- [ ] AC9: Pricing atualizado considerando MemPalace como diferencial
- [ ] AC10: Material de venda menciona "local-first memory" como talking point

## Esforço

XL — 1 sprint+ (1-2 semanas, incluindo spec, POC e material comercial)

## Dependências

- POSS-01 a POSS-04 validados (provam que MemPalace funciona)
- Decisão estratégica de seguir com Corporate OS como produto
- Spec atualizado pelo @pm (Morgan)

## Riscos específicos

| Risco | Mitigação |
|-------|-----------|
| Cliente exige features que MemPalace não tem | Avaliar gap; possível fork ou contribuir upstream |
| Lock-in com projeto open source de single author | Fork preventivo; manutenção própria como Plan B |
| Suporte técnico pesa em cliente enterprise | Charge premium tier para "managed memory" |
| Performance em base muito grande (>1M docs) | Não vendido para cliente >1M até validar; particionar |
| LGPD/GDPR — entity graph contém dados pessoais | Local-first ajuda; mas precisa data retention policies |

## Decisão

**Recomendação:** P2 — após validar tecnicamente em P0/P1.

**Valor estratégico:** Pode ser o diferencial que torna Corporate OS vendável vs alternativas SaaS. Justifica investimento mesmo se MemPalace não pegar tração interna.

**Decisão paralela necessária:** Sttan vai mesmo entrar no mercado de Corporate OS? Esta possibilidade depende da decisão estratégica.
