# POSS-10 — Knowledge Graph Cross-Projeto via Tunnels

## O que é

Usar tunnels do MemPalace para conectar wings de **diferentes projetos** do ecossistema Sttan, criando um knowledge graph cross-projeto que permita:

- Padrões aprendidos no ScalperEA aplicáveis ao Oasis
- Decisões de arquitetura no MyAIOS replicáveis no Corporate OS
- Insights de leads do KIA informando estratégia de outbound do Oasis

## Por que faz sentido

Mapeado em `cross-project-opportunities-2026-04-06.md`:
> "Projetos isolados (verificado: 9 projetos em D:/Projetos sem knowledge sharing)"

Hoje cada projeto é uma ilha. Padrões repetem mas não há mecanismo de sharing.

## Como funcionaria

### Estrutura de wings cross-projeto

```
~/.mempalace/palaces/
  ├── palace-myaios/
  │   └── wing_framework
  ├── palace-scalper/
  │   └── wing_trading
  ├── palace-kia/
  │   └── wing_sales
  ├── palace-oasis/
  │   └── wing_outbound
  └── palace-shared/        ← novo
      └── wing_patterns     ← cross-project insights
          ├── tunnel → palace-myaios
          ├── tunnel → palace-scalper
          ├── tunnel → palace-kia
          └── tunnel → palace-oasis
```

### Workflow de promoção de pattern

```
1. ScalperEA descobre padrão: "memory-first storage acelera backtest 10x"
2. Pattern é salvo em palace-scalper/wing_trading/hall_discoveries
3. kaizen-chief detecta: "este padrão é generalizável"
4. Pattern é promovido para palace-shared/wing_patterns
5. Tunnel cria links para wings de outros projetos relevantes
6. Próxima sessão @architect em qualquer projeto vê o pattern
```

## Acceptance criteria (rascunho)

- [ ] AC1: Palace `shared` criado em path neutro
- [ ] AC2: Pelo menos 4 palaces de projeto criados (myaios, scalper, kia, oasis)
- [ ] AC3: Pelo menos 3 tunnels funcionais
- [ ] AC4: Workflow de promoção documentado
- [ ] AC5: kaizen identifica candidatos a promoção automaticamente
- [ ] AC6: Demonstrar 1 caso real de pattern promovido entre 2 projetos
- [ ] AC7: Search cross-projeto via shared retorna resultados de múltiplas wings
- [ ] AC8: Sync incremental — não duplica dados, apenas referencia

## Esforço

L — 1 semana

## Dependências

- POSS-01 a POSS-04 todos validados
- Pelo menos 4 projetos com wings populadas
- Definição clara de critério de "promoção" (o que é pattern vs ruído)

## Riscos específicos

| Risco | Mitigação |
|-------|-----------|
| Tunnels do MemPalace podem não funcionar entre palaces separados | Verificar: pode requerer single palace com wings nomeadas |
| Pattern promovido perde contexto do projeto original | Manter link bidirecional + metadata de origem |
| Generalização incorreta — pattern não é aplicável | Review humano antes de promoção |
| Sync entre palaces gera complexidade | Considerar single palace global vs multi-palace |
| Performance degrada com busca cross-palace | Cap top_k; usar índice global |

## Decisão

**Recomendação:** P3 — investigar antes de comprometer. É a aplicação mais ambiciosa e tem maior incerteza técnica.

**Investigação necessária antes de prosseguir:**
1. MemPalace suporta tunnels entre palaces separados ou só intra-palace?
2. Single palace global vs multi-palace por projeto — qual tradeoff?
3. Quem decide promoção (humano, kaizen, automático)?

**Valor estratégico:** Se funcionar, é o mais transformador. Se não, é um gold-plated nice-to-have.
