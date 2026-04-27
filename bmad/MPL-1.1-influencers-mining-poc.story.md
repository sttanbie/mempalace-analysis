# MPL-1.1 — Influencers Mining POC (Validation Gate)

**Epic:** EPIC-MPL-001
**Status:** Draft (sandbox)
**Criado por:** @sm (River) — rascunho Claude
**Prioridade:** P0
**Estimativa:** S (1 dia)
**Executor:** @dev (Dex)
**Quality Gate:** @qa (Quinn)
**Quality Gate Tools:** [manual-review, octo-code-reviewer]
**Source:** `D:/Projetos/03 Sandbox/mempalace-analysis/possibilities/POSS-03-influencers-mining.md`

---

## Story

Como **arquiteto do ecossistema Sttan**,
quero **validar via POC isolada se MemPalace funciona no Windows e tem recall útil para nossos dados reais**,
para que **possamos decidir GO/NO-GO para todo o EPIC-MPL-001 antes de investir em adoção mais ampla**.

## Contexto Técnico

### Por que esta story é o gate

Esta é a primeira story do Epic MPL-001. Se ela falhar, **todo o resto do epic é cancelado**. É a forma de menor custo para validar:
- MemPalace instala em Windows nativo
- Recall em PT/EN para dados reais é >80%
- Knowledge graph é populado automaticamente
- Esforço real bate com estimativa

### Por que Influencers especificamente

| Critério | Justificativa |
|----------|---------------|
| Menor risco | Não é production, sem usuários, sem SLA |
| Maior fit conceitual | É um knowledge base usando infra de KB |
| Dados reais disponíveis | 8 intelligence.md já existem |
| Esforço mínimo | 1 dia |

### Path correto

`D:/Projetos/03 Sandbox/influencers-ai-tech/`

## Acceptance Criteria

- [ ] **AC1:** Venv Python isolado criado em `~/sandbox-mempalace/venv` (NÃO no AIOS principal)
- [ ] **AC2:** `pip install mempalace` completa sem erros no Windows nativo (Git Bash). Se falhar nativo, tentar WSL e documentar
- [ ] **AC3:** `mempalace init ~/sandbox-mempalace/palace-influencers` cria estrutura (ChromaDB + SQLite) sem erro
- [ ] **AC4:** `mempalace mine "D:/Projetos/03 Sandbox/influencers-ai-tech/" --mode general` processa todos os .md sem erro
- [ ] **AC5:** Wing `influencers-ai-tech` é criada automaticamente
- [ ] **AC6:** Pelo menos 5 rooms são detectadas (influencers individuais ou tópicos)
- [ ] **AC7:** Knowledge graph SQLite contém pelo menos 20 entities extraídas
- [ ] **AC8:** Suite de 13 queries de teste — pelo menos 10/13 retornam conteúdo relevante na top-3:
  - **EN (10):**
    - "karpathy knowledge base pattern"
    - "addyosmani code review framework"
    - "artem retrospective second brain"
    - "metaclaw skill extraction"
    - "compounding loop intelligence"
    - "obsidian sync personal os"
    - "anti rationalization patterns"
    - "dream cycle consolidation"
    - "memory hooks compiler"
    - "skill marketplace catalog"
  - **PT-BR (3):** — gap kaizen B-2
    - "padrão karpathy de base de conhecimento"
    - "ciclo de extração de habilidades automatizado"
    - "consolidação de memória e sonhos"
- [ ] **AC8a:** Recall PT-BR ≥ 60% das queries (pelo menos 2/3) — se for 0/3, documenta limitação conhecida (NÃO é NO-GO automático, mas reduz valor para nosso ecossistema PT-BR)
- [ ] **AC8b:** Verificação de saúde do upstream MemPalace — gap kaizen "single author risk":
  - Quantos commits no `main` branch nos últimos 30 dias? (mínimo aceitável: 1)
  - Quantos contributors distintos nos últimos 90 dias? (mínimo aceitável: 1, idealmente ≥2)
  - Issues abertas há >30 dias sem resposta? (mínimo aceitável: <50% das open issues)
  - Última release: a quantos dias? (mínimo aceitável: <90 dias)
  - **Resultado:** se ≥2 critérios falharem, escalar risco no relatório e marcar MPL-2.6 (fork+abstração) como **bloqueante** para Sprint 2 (não opcional)
- [ ] **AC8c:** Plano C — Docker fallback documentado (gap kaizen B-1):
  - Se install nativo Windows falhar E WSL falhar, tentar `docker run -v ./palace:/palace mempalace:latest mine /palace`
  - Documentar Dockerfile mínimo (5 linhas) usado
- [ ] **AC9:** Relatório `D:/Projetos/03 Sandbox/mempalace-analysis/bmad/poc-results-mpl-1.1.md` documenta:
  - Versão do MemPalace e Python instalada
  - Comandos exatos executados
  - Output do mining (rooms detectadas, entities extraídas)
  - Tabela de queries × resultados × verdict (HIT/PARTIAL/MISS)
  - Tempo total gasto
  - Decisão GO/NO-GO com justificativa
- [ ] **AC10:** Decisão GO/NO-GO documentada e comunicada ao @pm para próximas stories

## Scope

### IN
- Install MemPalace em venv isolado
- Mining dos 8 intelligence.md existentes
- Suite de 10 queries de teste em PT/EN
- Documentação de resultados
- Decisão GO/NO-GO

### OUT
- Adoção no AIOS principal (story MPL-2.1)
- Hooks de save/precompact (story MPL-1.2)
- Agent diaries (story MPL-2.2)
- Modificação dos intelligence.md originais

## Riscos

- **R1:** ChromaDB requer C++ build tools no Windows
  - **Mitigação:** Plano B = WSL. Se WSL também falhar, documentar como NO-GO técnico.
- **R2:** Recall ruim em PT-BR (modelo embedding pode ser EN-only)
  - **Mitigação:** Testar queries em PT e EN separadamente; se PT for ruim, documentar como limitação conhecida (não NO-GO)
- **R3:** Mining não preserva estrutura dos .md (frontmatter, headings)
  - **Mitigação:** Inspecionar drawers para verificar; ajustar mode se necessário
- **R4:** Esforço excede 1 dia
  - **Mitigação:** Cap rígido em 1.5 dia. Se exceder, é fail e re-avaliar abordagem.

## File List

- `~/sandbox-mempalace/venv/` (novo) — venv isolado
- `~/sandbox-mempalace/palace-influencers/` (novo) — palace de teste
- `D:/Projetos/03 Sandbox/mempalace-analysis/bmad/poc-results-mpl-1.1.md` (novo) — relatório de POC

## Dev Notes

### Pré-flight checklist (antes de começar)
1. Confirmar que `D:/Projetos/03 Sandbox/influencers-ai-tech/` existe e tem .md
2. Confirmar Python 3.9+ instalado: `python --version`
3. Confirmar pip funcional: `pip --version`
4. Backup mental: este POC é descartável, não toca production

### Comando de install esperado
```bash
mkdir -p ~/sandbox-mempalace
cd ~/sandbox-mempalace
python -m venv venv
source venv/Scripts/activate  # Git Bash no Windows
pip install mempalace
mempalace --version
```

### Suite de queries esperada
Documentar resultado de cada query com:
- Query exata
- Top 3 resultados retornados
- Verdict: HIT (relevante na top 1) / PARTIAL (top 2-3) / MISS (não relevante)
- Notas

### Critério final GO/NO-GO

**GO se:**
- Install funcionou em <2h, sem hacks maiores
- Mining completou sem erro
- ≥8/10 queries com verdict HIT ou PARTIAL
- Tempo total ≤1 dia

**NO-GO se:**
- Install falhou após >2 tentativas (incluindo WSL)
- Mining falhou
- <6/10 queries com verdict HIT/PARTIAL
- Tempo total >1.5 dia
- Qualquer dado dos intelligence.md foi corrompido

## Anti-Rationalization Table

| Desculpa | Realidade |
|----------|-----------|
| "Vou instalar globalmente para ser mais rápido" | Venv isolado é não-negociável; protege ambiente principal |
| "POC parcial é suficiente, não preciso testar 10 queries" | A decisão GO/NO-GO depende de evidência empírica, não impressão |
| "Vou pular WSL e desistir se nativo falhar" | WSL é mitigação obrigatória do R1 antes de declarar NO-GO |
| "É só POC, não preciso documentar" | Sem relatório, a decisão fica em "achismo" e não justifica os próximos sprints |

## QA Criteria

@qa deve verificar:
1. Todos os 10 ACs marcados
2. Relatório `poc-results-mpl-1.1.md` existe e tem todas as seções
3. Decisão GO/NO-GO está justificada com evidências
4. Venv isolado, sem contaminação do ambiente AIOS
5. Nenhum arquivo em `influencers-ai-tech/` foi modificado
