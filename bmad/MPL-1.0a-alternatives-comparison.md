# MPL-1.0a — Alternatives Comparison: Mem0 vs Letta vs MemPalace

**Executado em:** 2026-04-08
**Trigger:** Gap kaizen ALTA T-2 (não comparou alternativas antes de comprometer)
**Tempo gasto:** ~30min
**Decisão final:** ver seção "Veredito" no fim

---

## Critérios de Avaliação

Critérios derivados das necessidades específicas do ecossistema Sttan:

| # | Critério | Por que importa |
|---|----------|-----------------|
| 1 | Local-first (sem LLM externo obrigatório) | Constitution Art. I + zero API cost |
| 2 | Hooks Claude Code nativos | Automação `/compact` + save em sessão |
| 3 | Agent diaries / persistence | @dev/@qa/@architect com memória cross-session |
| 4 | Knowledge graph | Relações temporais (ScalperEA, Influencers) |
| 5 | Hierarquia (wings/rooms ou equivalente) | Organização por projeto + halls semânticos |
| 6 | MCP integration | Acesso direto via Claude Code |
| 7 | Tração / sustentabilidade | Risco de abandono |
| 8 | Maturidade | Production-ready vs alpha |
| 9 | License compatível com uso comercial | Corporate Multi-Agent OS |
| 10 | Custo de migração se abandonar | Lock-in real |

---

## Comparação Tabular

| Critério | Mem0 | Letta (ex-MemGPT) | MemPalace |
|----------|------|-------------------|-----------|
| **License** | Apache 2.0 ✅ | Apache 2.0 ✅ | MIT ✅ |
| **GitHub Stars** | 52.4k 🔥 | 21.9k ✅ | ~baixa ⚠️ |
| **Mantenedor** | YC S24 + Prateek Chhikara | Comunidade 100+ contribs | Single author ⚠️ |
| **Atividade** | 2,093 commits ativos | 176 releases (último 31/03/2026) | Repo ativo abr/2026 |
| **Local-first** | ❌ Requer LLM externo | ✅ Model agnostic | ✅ Zero API |
| **Hooks Claude Code** | Plugin genérico (.claude-plugin) | ❌ Não confirmado | ✅ save + precompact nativos |
| **Agent diaries** | ⚠️ Multi-nível (user/session/agent) | ✅ Memory blocks (human/persona) | ✅ Diaries dedicados por agente |
| **Knowledge graph** | ❌ Não mencionado | ❌ Não confirmado | ✅ SQLite triples temporais |
| **Hierarquia** | Multi-nível plana | Memory blocks simples | Wings/Rooms/Halls/Closets/Drawers ✅ |
| **MCP integration** | ❌ Não confirmado | ❌ Não confirmado | ✅ 19 MCP tools prontas |
| **Benchmark publicado** | +26% LOCOMO vs OpenAI Memory | Tem leaderboard próprio | 96.6% LongMemEval (raw) |
| **Skills/subagents** | ❌ | ✅ | ⚠️ Via wings |
| **CLI próprio** | ❌ (só pip/npm) | ✅ Letta Code | ✅ `mempalace` CLI |
| **Modelo de negócio** | Freemium (app.mem0.ai) | OSS + plataforma | OSS puro |
| **Risco abandono** | BAIXO 🟢 | BAIXO 🟢 | MÉDIO 🟡 |
| **Maturidade** | ALTA 🟢 | ALTA 🟢 | MÉDIA 🟡 |

---

## Análise Qualitativa

### Mem0 — DESCLASSIFICADO para nosso caso

**Motivos:**
1. **Requer LLM externo obrigatório** — viola o espírito de "zero API cost". Mesmo que use API local (Ollama, vLLM), adiciona complexidade.
2. **Sem hooks Claude Code nativos** — apenas plugin genérico, não os hooks específicos `save`/`precompact`.
3. **Hierarquia mais simples** — multi-nível plana (user/session/agent) é menos rica que wings/rooms/halls.
4. **Modelo de negócio freemium** — app.mem0.ai sugere monetização agressiva futura.

**Pontos fortes (que NÃO usaríamos):**
- 52.4k stars + YC S24 = sustentabilidade alta
- Otimizado para casos de uso "chatbot lembra cliente"
- Bom para SaaS com usuários finais (não nosso caso)

**Veredito:** Mem0 é excelente para **produtos voltados a usuários finais** que precisam de memória personalizada via API. **Não é nosso caso.**

---

### Letta (ex-MemGPT) — CANDIDATO REAL

**Motivos a favor:**
1. **Model agnostic** — pode rodar 100% local com qualquer modelo
2. **100+ contribuidores** — sustentabilidade muito superior ao MemPalace
3. **Apache 2.0** + sem freemium
4. **Letta Code CLI** — bem mantido, releases frequentes
5. **Skills e subagents nativos** — alinha bem com AIOS
6. **Persistence de agentes** — equivalente a agent diaries
7. **Memory blocks** — mais elegantes/simples que wings/rooms (menos overhead conceitual)

**Motivos contra:**
1. **Sem hooks Claude Code nativos** — precisaríamos escrever wrapper bash/Python
2. **Sem MCP tools prontas** — precisaríamos criar
3. **Sem knowledge graph nativo** — precisaríamos SQLite separado
4. **Arquitetura voltada para "Letta agents"** — não para enriquecer agentes externos como Claude Code
5. **Memory blocks são planos** — não tem hierarquia profunda (wings → rooms → halls)
6. **Requer Node.js 18+** — uma dependência adicional

**Esforço de adoção:**
- ~2-3 dias para escrever wrappers (hooks + MCP tools + knowledge graph)
- vs ~4h do MemPalace (já vem pronto)

---

### MemPalace — POSIÇÃO ATUAL

**Motivos a favor:**
1. **Hooks Claude Code nativos** ✅ (save + precompact)
2. **19 MCP tools prontas** ✅
3. **Hierarquia mais rica** (wings/rooms/halls/closets/drawers)
4. **Knowledge graph SQLite nativo** ✅
5. **Agent diaries dedicados** (não é só "memory blocks")
6. **Plug-and-play para nosso caso específico** (Claude Code + AIOS)
7. **Zero LLM externo** — alinha 100% com Constitution

**Motivos contra:**
1. **Single author** — risco de abandono se ele desistir
2. **Tração baixa** vs Mem0/Letta (poucas stars, comunidade pequena)
3. **AAAK confusion** — autores admitiram que claims iniciais eram exageradas
4. **Maturidade média** — não tem 100+ contribs como Letta

---

## Trade-off Real

A decisão **não é técnica, é sobre risco vs esforço:**

| Opção | Esforço inicial | Risco abandono | Fit funcional |
|-------|----------------|----------------|---------------|
| **Mem0** | Médio (precisa LLM setup) | BAIXO | RUIM (não local-first) |
| **Letta** | Alto (precisa wrappers) | BAIXO | BOM (mas falta hooks/MCP) |
| **MemPalace** | Baixo (plug-and-play) | MÉDIO | EXCELENTE (purpose-built) |

**Cenários:**

| Se prioridade é... | Escolha |
|-------------------|---------|
| Velocidade de implementação | MemPalace (4h vs 3 dias) |
| Sustentabilidade longo prazo | Letta (100+ contribs) |
| Produto comercial enterprise | Letta (mais maduro, sem risco abandono) |
| POC interno rápido | MemPalace |
| Independência de tecnologia | Letta (model agnostic) |

---

## Veredito Final

### Decisão: **MemPalace para POC + Letta como Plan B documentado**

**Justificativa:**

1. **MemPalace é o melhor fit purpose-built** — hooks nativos + MCP + knowledge graph + hierarquia rica = exatamente o que precisamos
2. **Esforço para Letta é proibitivo agora** — 3 dias só de wrappers vs 1 dia de POC do MemPalace
3. **Risco de abandono é REAL mas mitigável** — fork preventivo no Sprint 2 + documentar migration path para Letta
4. **Mem0 está fora** — requirement de LLM externo é incompatível com nosso CLI-first/zero-API

### Ações resultantes

**Para o EPIC-MPL-001:**

1. ✅ **Manter MemPalace como ferramenta principal**
2. ➕ **Adicionar Story MPL-2.6 — Fork Preventivo + Migration Path Letta**
   - Fork do repo MemPalace para `github.com/sttan/mempalace-fork`
   - Documentar como migrar para Letta se MemPalace abandonar
   - Wrappers de abstração: nosso código não chama `mempalace.*` direto, chama `memory_layer.*` que internamente usa MemPalace
3. ➕ **Adicionar AC ao MPL-1.1:** verificar contributors ativos do MemPalace; se <2 commits/mês, escalar risco
4. ➕ **Atualizar `06-recommendation.md`** com seção "Alternativas avaliadas e descartadas"

**Para o EPIC-CPS-001:**

5. ➕ **Skill `/init-curated-project` deve ter abstração de memory layer** — permitir trocar provider sem reescrever projeto

---

## Anti-Rationalization

| Desculpa | Realidade |
|----------|-----------|
| "MemPalace é mais rico, então é melhor" | Riqueza ≠ valor. Letta tem 100+ contribs e é mais sustentável. |
| "Letta dá muito trabalho, vou ignorar" | Letta dá trabalho HOJE. Se MemPalace abandonar, vai dar muito mais trabalho amanhã. |
| "Single author não é problema, é só não usar" | Single author que abandonar deixa nossos dados em ChromaDB sem ferramenta. Migration cost real. |
| "Mem0 é freemium, é cilada" | Mem0 OSS é Apache 2.0; o problema é o requirement de LLM, não o pricing. |

---

## Próximos Passos

1. ✅ Comparação executada e documentada
2. ⏳ Atualizar `06-recommendation.md` com seção "Alternativas avaliadas"
3. ⏳ Adicionar MPL-2.6 ao EPIC-MPL-001
4. ⏳ Adicionar AC de "verificar contributors ativos" ao MPL-1.1
5. ⏳ Comunicar veredito ao usuário para aprovação

## Sources

- https://github.com/mem0ai/mem0 (52.4k stars, YC S24, Apache 2.0)
- https://github.com/letta-ai/letta (21.9k stars, 100+ contribs, Apache 2.0)
- https://github.com/milla-jovovich/mempalace (single author, MIT)
- README de cada repo (fetched 2026-04-08)
