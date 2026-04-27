# POSS-04 — Trade Journal ScalperEA com Entity Graph

## O que é

Trade journal automatizado para ScalperEA usando MemPalace, com:
- Wing `scalper` por par de moedas (`wing_eurusd`, `wing_xauusd`, etc.)
- Hall_events para cada trade executado
- Hall_facts para setups validados
- Hall_advice para lições aprendidas
- Entity graph: par × timeframe × setup × resultado × condição de mercado

## Por que faz sentido

Mapeado como P1 em `cross-project-opportunities-2026-04-06.md`:
> "Trade journal via retrospective skill — capturar learnings de cada backtest/trade"

ScalperEA é o **maior fit do ecossistema** porque trading é inerentemente:
- **Memory-hungry** — precisa lembrar setups passados
- **Repetitivo** — mesmos padrões em condições semelhantes
- **Mensurável** — outcomes binários (winner vs loser)

Sem journal estruturado, traders repetem erros e não capitalizam acertos. Com MemPalace, o backtest de hoje informa o trade de amanhã.

## Como funcionaria

### Workflow após cada backtest

```python
from mempalace import Palace

palace = Palace("./palace-scalper")

# Após backtest
palace.write(
    wing="eurusd",
    room="strategy_breakout_1h",
    hall="events",
    content={
        "date": "2026-04-08",
        "setup": "breakout_consolidation",
        "entry": 1.0850,
        "exit": 1.0890,
        "result": "+40 pips",
        "market_condition": "low_volatility_asian_session",
        "duration_minutes": 45
    }
)

# Antes do próximo trade
similar = palace.search(
    wing="eurusd",
    query="breakout consolidation low volatility asian"
)
# Retorna 5 trades passados com mesma condição → estatística + decisão informada
```

### Entity graph SQLite

Triples temporais:
- `(setup_breakout_1h) → (winner_in) → (asian_session)` validade: 2026-Q1+
- `(setup_breakout_1h) → (loser_in) → (london_open)` validade: 2026-Q1+

Permite query: "qual setup performa melhor em low volatility?"

## Acceptance criteria (rascunho)

- [ ] AC1: Palace inicializado em `D:/Projetos/scalper/palace-scalper/`
- [ ] AC2: Wings criadas para os 3 pares principais
- [ ] AC3: Pelo menos 50 trades históricos importados como hall_events
- [ ] AC4: Pelo menos 10 setups validados como hall_facts
- [ ] AC5: Entity graph com 30+ triples
- [ ] AC6: Query "best setup low volatility" retorna setups ranqueados por win rate
- [ ] AC7: Hook automático após cada backtest grava no journal
- [ ] AC8: Dashboard CLI: `mempalace stats wing_eurusd` mostra winrate, avg pips, melhores setups
- [ ] AC9: Documentação em `docs/trade-journal-mempalace.md` no projeto ScalperEA
- [ ] AC10: Demonstrar 1 trade real onde lookup evitou setup historicamente perdedor

## Esforço

M — 2 dias (incluindo importação histórica + hook + 10 trades de validação)

## Dependências

- POSS-03 validado (MemPalace funciona no Windows)
- ScalperEA backtest engine acessível
- Histórico de pelo menos 50 trades em formato estruturado (CSV/JSON)

## Riscos específicos

| Risco | Mitigação |
|-------|-----------|
| Entity graph SQLite não escala para >10k trades | Particionar por ano/par; arquivar antigos |
| Triples temporais ficam stale (setups deixam de funcionar) | Validity windows nativas do MemPalace resolvem |
| Hook automático fica lento e atrapalha trading live | Async write; nunca bloquear thread principal |
| Backtest engine não é Python | Wrapper CLI: trade → JSON → mempalace write |

## Decisão

**Recomendação:** P1 — executar após POSS-01 + POSS-03 validados.

**Valor estratégico:** Diferencia ScalperEA de competidores com "edge memory" — algo que retail traders raramente têm.

**Métrica de sucesso 30 dias:** demonstrar que pelo menos 3 trades foram melhorados (skip de setup ruim ou size up de setup bom) por consulta ao journal.
