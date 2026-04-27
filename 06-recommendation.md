# 06 — Recomendação Priorizada

## TL;DR

**MemPalace agrega valor real em 4 frentes do ecossistema Sttan:**

1. **Hooks de save/precompact** → automatizam protocolo de memória manual do AIOS
2. **Agent diaries** → dão memória persistente a agentes (AIOS + Corporate OS)
3. **Knowledge graph temporal** → encaixe crítico em ScalperEA (trading) e Influencers (extração)
4. **Feature de produto** → diferencial competitivo do Corporate Multi-Agent OS

**Menor risco, maior retorno:** começar pelo POC no Influencers (1 dia de trabalho, valida conceito).

---

## Priorização Final

### P0 — Esta semana (validar conceito)

| Item | Projeto | Esforço | Valor |
|------|---------|---------|-------|
| POC mining no Influencers AI Tech | Influencers | 1 dia | Valida MemPalace para o ecossistema inteiro |
| POC precompact_hook standalone | MyAIOS | 4h | Resolve dor real de perda de contexto |

**Critério de sucesso P0:**
- Influencers: query "karpathy KB pattern" retorna intelligence.md correto com >80% confiança
- AIOS: hook executa antes de `/compact` e salva sem corromper memory/

### P1 — Após validação (expansão controlada)

| Item | Projeto | Esforço | Valor |
|------|---------|---------|-------|
| Trade journal MemPalace | ScalperEA | 2 dias | Cobre P1 mapeado em cross-project-opportunities |
| Agent diaries para @dev, @qa, @architect | MyAIOS | 1 dia | Memória cross-session por agente |
| Mining batch Materiais $100M Club | $100M Club | 4h | Transforma 12 PDFs em KB pesquisável |

### P2 — Médio prazo (integração produto)

| Item | Projeto | Esforço | Valor |
|------|---------|---------|-------|
| Feature MemPalace no Corporate Multi-Agent OS | Corporate OS | 1 sprint | Diferencial competitivo de produto |
| Wrapper Python para KIA v2 | KIA v2 | 1 sprint | Enrichment tracking + lead context persistence |
| Wrapper Python para Oasis Outbound | Oasis | 1 sprint | Campaign learning |
| Squad piloto: kaizen com diary | MyAIOS | 4h | Meta-validação |

### P3 — Investigar antes de decidir

| Item | Por que investigar |
|------|-------------------|
| Squads adicionais (knowledge-extraction, resource-intake, aios-forge) | Confirmar valor real após P1/P2 |
| Substituição parcial de Obsidian para casos sem visualização | Validar com 1 caso antes de generalizar |
| Mining de conversas antigas Claude/ChatGPT | Avaliar custo/benefício real |

### Não Adotar

| Item | Razão |
|------|-------|
| AAAK compression | Lossy + regressão de benchmark |
| Substituir MEMORY.md atual | Funciona, é curado, não quebra |
| Plugin marketplace install global | Risco de breakage; preferir venv isolado |
| Adoção big-bang em todos squads | Validar incrementalmente |

---

## Sequência Executiva Recomendada

```
Semana 1: POC Influencers (P0)
  ↓ se OK
Semana 2: POC precompact AIOS + Trade journal ScalperEA
  ↓ se OK
Semana 3: Agent diaries AIOS + Mining $100M Club
  ↓ se OK
Sprint 1 (próximo mês): Corporate Multi-Agent OS + Wrappers KIA/Oasis
```

**Decision gate em cada checkpoint:** se POC falhar, parar e re-avaliar antes de seguir.

---

## Gaps que MemPalace **NÃO** resolve

Para ser honesto, MemPalace é um ponto de injeção, não a resposta para tudo:

- ❌ Não substitui BMAD workflows ou story-driven development
- ❌ Não resolve orquestração multi-agente (continua LangGraph/OpenSquad)
- ❌ Não faz code review (continua CodeRabbit + octo-code-reviewer)
- ❌ Não substitui Obsidian para casos onde graph visual é o valor
- ❌ Não é observability (métricas, logs, traces) — é memória semântica
- ❌ Não resolve race condition / atomic task checkout
- ❌ Não substitui auto-memory atual do MyAIOS — complementa

---

## Recomendação Final ao Usuário

**Primeiro projeto a fazer:** POC no Influencers AI Tech.

**Justificativa:**
1. Menor risco (projeto não é production)
2. Maior fit conceitual (knowledge base ↔ knowledge base infrastructure)
3. Esforço mínimo (1 dia)
4. Valida tudo o que precisamos para decidir os próximos passos
5. Se funcionar, gera caso de uso real para apresentar ao kaizen e justificar expansão

**Fallback se Influencers POC falhar:**
- Parar adoção
- Documentar por que falhou em `06b-poc-failure-analysis.md`
- Reavaliar alternativas (Letta como Plan B documentado — ver `bmad/MPL-1.0a-alternatives-comparison.md`)

---

## Alternativas Avaliadas (atualizado 2026-04-08)

Análise completa em `bmad/MPL-1.0a-alternatives-comparison.md`. Resumo:

| Alternativa | Status | Por quê |
|-------------|--------|---------|
| **Mem0** | ❌ DESCLASSIFICADO | Requer LLM externo obrigatório (viola CLI-first/zero-API) |
| **Letta (ex-MemGPT)** | 🟡 PLAN B | Mais maduro (100+ contribs), Apache 2.0, model agnostic. Mas sem hooks/MCP nativos — 3 dias de wrappers vs 1 dia MemPalace |
| **MemPalace** | ✅ ESCOLHIDO | Hooks Claude Code nativos + 19 MCP tools + knowledge graph + hierarquia rica = purpose-built para nosso caso |

**Risco aceito:** Single author do MemPalace. **Mitigação:** fork preventivo + abstração (memory_layer wrapper) + migration path Letta documentado.

## TCO Total (Total Cost of Ownership) — adicionado por gap kaizen CA-1

### Custos diretos
- License: $0 (MIT)
- Runtime: $0 (local)
- API: $0 (zero LLM calls)

### Custos indiretos

| Item | Estimativa | Notas |
|------|-----------|-------|
| Implementação MPL-001 (Sprints 1-3) | ~48h | 6 dias úteis |
| Implementação CPS-001 (Sprints 1, 3, 4 — independentes) | ~34h | 4 dias úteis |
| Manutenção mensal estimada | ~6h/mês | Updates + ajustes |
| Risk-adjusted custo de falha (30% × 48h) | ~14h | Esperado, não certeza |
| Migration cost para Letta (se MemPalace abandonar) | ~24h | Plan B documentado |
| Onboarding outro dev no padrão (se houver) | ~4h | Por dev |
| Storage local ChromaDB (5 projetos × 100MB-1GB) | ~5GB | Sem custo monetário |

**Total esforço inicial (esperado):** ~96h ≈ 12 dias úteis
**Total esforço inicial (worst case com fail):** ~134h ≈ 17 dias úteis
**Manutenção anual:** ~72h ≈ 9 dias úteis

### Cost-of-doing-nothing

Continuar com `memory/MEMORY.md` manual e busca via grep:
- Tempo perdido buscando info: ~30min/dia (estimado, requer baseline real)
- 30min/dia × 250 dias úteis = ~125h/ano
- **Break-even em ~9 meses** se MemPalace economizar a maior parte do tempo de busca
- Se economizar só metade: break-even em 18 meses

### Oportunidade alternativa (custo de não fazer outra coisa)

96h podem ser usadas para:
- Concluir Sprint Sprint-3 do EPIC-ESS-001 (8 stories restantes)
- Implementar trade journal manual no ScalperEA (sem MemPalace)
- Construir 2-3 squads novos para AIOS

**Decisão informada por TCO:** GO em MemPalace **se** baseline real confirmar >20min/dia perdidos em busca de memória. Se baseline mostrar <10min/dia, MemPalace não paga em <2 anos — re-avaliar.
