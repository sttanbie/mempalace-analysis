# POSS-09 — Squad Piloto: Kaizen com Diary Persistente

## O que é

Squad piloto onde **kaizen** é o primeiro squad AIOS a usar MemPalace, dando memória persistente aos seus 7 agentes:

- bottleneck-hunter
- topology-analyst
- performance-tracker
- capability-mapper
- tech-radar
- cost-analyst
- kaizen-chief

## Por que faz sentido

Kaizen é o **meta-squad** que analisa os outros squads. Hoje:
- Cada análise começa do zero
- Bottlenecks recorrentes não são lembrados
- Recomendações se perdem entre execuções

Com diários:
- bottleneck-hunter acumula padrões de gargalos
- topology-analyst lembra decisões passadas de arquitetura de squad
- kaizen-chief consolida em "memória institucional do AIOS"

**Por que kaizen primeiro:** se MemPalace ajuda o squad que analisa todo o ecossistema, ele naturalmente vai recomendar para outros squads. **Validação meta-orgânica.**

## Como funcionaria

### Diários por agente

```yaml
# .mempalace/agents/kaizen/
bottleneck-hunter_diary.md
topology-analyst_diary.md
performance-tracker_diary.md
capability-mapper_diary.md
tech-radar_diary.md
cost-analyst_diary.md
kaizen-chief_diary.md
```

### Workflow no `wf-ecosystem-analysis`

```
1. kaizen-chief inicia análise
2. Cada agente lê seu próprio diary (últimas 5 entradas)
3. Análise é feita com contexto histórico
4. Findings são consolidados pelo chief
5. Cada agente escreve no diary o que aprendeu
6. wing_kaizen tem hall_events com a análise completa
```

### Wing especial: `wing_aios_health`

Wing dedicada à saúde do AIOS, populada apenas pelo kaizen, contendo:
- Bottlenecks históricos com timestamps
- Tech debt mapeado
- Performance trends
- Cost analysis longitudinal

## Acceptance criteria (rascunho)

- [ ] AC1: 7 diary files criados em `.mempalace/agents/kaizen/`
- [ ] AC2: Workflow `wf-ecosystem-analysis` modificado para ler diaries no startup
- [ ] AC3: Workflow modificado para escrever findings nos diaries no encerramento
- [ ] AC4: Wing `aios_health` criada e populada após 1 análise completa
- [ ] AC5: Demonstrar 1 caso onde diary lookup mudou a análise (ex: "já mapeei esse bottleneck há 2 semanas, ainda persiste")
- [ ] AC6: Performance trends visíveis após 3 análises consecutivas
- [ ] AC7: Não exceder 1k tokens de contexto adicional por agente kaizen
- [ ] AC8: Documentação em `squads/kaizen/MEMPALACE-INTEGRATION.md`

## Esforço

S — 4h

## Dependências

- POSS-01 (hooks AIOS) instalado
- POSS-02 (agent diaries pattern) validado
- Squad kaizen rodando normalmente

## Riscos específicos

| Risco | Mitigação |
|-------|-----------|
| Diary entries de baixa qualidade poluem análise | Filtro: só persistir findings com confidence >80% |
| Kaizen fica "preso" em padrões antigos | Purge FIFO + revisão mensal |
| Workflow lento por leitura de 7 diaries | Cap em 5 entries × 100 tokens cada |
| Conflito com kaizen workflows existentes (`wf-ecosystem-analysis.yaml`) | Modificação aditiva, não destrutiva |

## Decisão

**Recomendação:** GO em P1 (após POSS-02 validado).

**Valor estratégico:** Validação meta-orgânica. Se o squad que analisa o sistema usa, o sistema se beneficia recursivamente.

**Métrica de sucesso 30 dias:** demonstrar que pelo menos 2 análises kaizen citaram explicitamente um diary entry passado para informar nova recomendação.
