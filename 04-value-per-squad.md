# 04 — Valor por Squad

Mapeamento MemPalace × squads ativos em `D:/Projetos/MyAIOS/squads/`.

## Top 15 Squads Beneficiados

| Squad | Aplicação MemPalace | Valor |
|-------|---------------------|-------|
| **kaizen** | Diário de bottlenecks/performance entre sessões; knowledge graph de tech debt recorrente | **ALTO** |
| **knowledge-extraction-squad** | Uso literal — é o próprio caso de uso do MemPalace | **CRÍTICO** |
| **resource-intake-squad** | Diário de recursos avaliados — evita re-avaliar coisas já scouted | **CRÍTICO** |
| **nsc-nexus** | Memory entre squad-architect e squad-publisher para consistência | **ALTO** |
| **deep-research** | Wings por tópico de pesquisa; entity graph de fontes citadas | **ALTO** |
| **kia-v2-squad** | Wings por lead, diário de objeções vencidas | **ALTO** |
| **lead-intelligence** | Wing por lead → hall_discoveries (insights por ICP) | **ALTO** |
| **aios-forge-squad** | Diário por agente forjado; patterns de squads que funcionaram | **ALTO** |
| **squad-creator / nirvana-squad-creator** | Memory de squads já criadas → evita duplicação + acelera novas | **ALTO** |
| **soc-alert-triage** | Knowledge graph de alertas × falsos positivos × padrões reais | **ALTO** |
| **omnichannel-revops-squad** | Entity graph cliente × touchpoints × outcomes | **ALTO** |
| **data-squad** | Hall_facts para schemas validados; data lineage | **MÉDIO-ALTO** |
| **lgpd-saas-squad** | Knowledge graph de artigos LGPD × casos × decisões | **MÉDIO** |
| **content-factory-squad** | Wings por canal → closets de conteúdos publicados + performance | **MÉDIO** |
| **brainstormind** | Closets de ideias por sessão; tunnels cross-projeto | **MÉDIO** |

## Squads onde NÃO é prioridade

| Squad | Razão |
|-------|-------|
| webapp-defender | Security é stateless por natureza; memória ajuda pouco |
| ultimate-landingpage | Session-based, não há valor em persistir entre clientes |
| token-optimizer | Já é um otimizador; adicionar memória é overhead |
| campaign-qa | Cada campanha é isolada |
| legal-analyst | Precedentes estão em DBs externos |

## Por que kaizen é especial

O squad **kaizen** tem um valor único: ele é o **meta-squad** que analisa os outros squads. Se kaizen usar MemPalace, ele pode:

1. **Memória de análises anteriores** — evitar re-analisar o mesmo squad 3 vezes por mês
2. **Entity graph:** squad × bottleneck × solução tentada × resultado
3. **Diary:** bottleneck-hunter acumula padrões de gargalos recorrentes
4. **Cross-session learning:** "já vi esse padrão no content-factory-squad há 2 semanas"

Kaizen é o **squad ideal para validar** a adoção — se MemPalace ajuda o squad que analisa o ecossistema, ele naturalmente recomenda para outros.

## Aplicação para Produtos Conceituais

### Corporate Multi-Agent OS (`docs/concepts/corporate-multi-agent-os.md`)

**Fit ALTO.** Cada squad do cliente teria seu próprio wing + diário persistente. CTO Agent teria entity graph de decisões.

**MemPalace vira feature core do produto:** *"memória persistente por squad, local, zero custo de API — seus dados nunca saem da sua infraestrutura"*.

Isso é um **diferencial competitivo real** contra soluções SaaS que enviam dados para OpenAI/Anthropic.

### SEO Squad (`docs/concepts/seo-squad.md`)

**Fit MÉDIO.** Wings por cliente → rooms por página → hall_facts (keywords ranqueadas, backlinks conquistados). Utilitário, não transformador.

## Ranking de Fit por Squad (top 10)

| Rank | Squad | Fit | Esforço piloto |
|------|-------|-----|----------------|
| 1 | knowledge-extraction-squad | Crítico | 2h |
| 2 | resource-intake-squad | Crítico | 2h |
| 3 | kaizen | Alto | 4h |
| 4 | aios-forge-squad | Alto | 4h |
| 5 | nirvana-squad-creator | Alto | 4h |
| 6 | deep-research | Alto | 2h |
| 7 | nsc-nexus | Alto | 2h |
| 8 | kia-v2-squad | Alto | 1 semana |
| 9 | lead-intelligence | Alto | 4h |
| 10 | soc-alert-triage | Alto | 4h |
