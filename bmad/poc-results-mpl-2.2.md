# POC Results — MPL-2.2 Agent Diaries

**Executado em:** 2026-04-17
**Tempo:** ~30 min
**Status:** ✅ **Done**

---

## Resultados por AC

| AC | Critério | Resultado | Status |
|----|----------|-----------|--------|
| AC1 | `~/.mempalace/agents/` com 3 configs | `dev.json`, `qa.json`, `architect.json` criados | ✅ |
| AC2 | `diary_write(agent, content)` salva entry | 5 entries por agente = 15 total gravadas no palace | ✅ |
| AC3 | `diary_read(last_n=5)` ordenado por filed_at desc | Confirmado: `[1]` é o mais recente | ✅ |
| AC4 | Entries em texto puro sem AAAK | ChromaDB verbatim, raw mode | ✅ |
| AC5 | ≥3 entries bootstrap por agente | 5 entries por agente (15 total) | ✅ |
| AC6 | 1 caso onde diary lookup evitaria re-trabalho | Ver abaixo | ✅ |
| AC7 | ≤500 tokens por agente (5 entries) | @dev ~172 · @qa ~157 · @arch ~141 | ✅ |
| AC8 | Snippet de integração documentado | `packages/memory_layer/agent_diary_convention.md` | ✅ |
| AC9 | Este relatório | Este arquivo | ✅ |

---

## AC6 — Caso real de valor

**Entrada no diário @dev:**
> "mempalace.yaml rooms precisam ter keywords com os nomes HIFENIZADOS das pastas (notebook-1-hawk), não underscored (notebook_1_hawk). Miner faz candidate in folder_part — sem match com underscore vs hyphen."

**Impacto:** Se @dev consultasse este diário antes de configurar rooms em um novo projeto, não precisaria debugar 2h o "Bug 4" (rooms ignoradas pelo mine). Esse bug custou todo o tempo de performance investigation do POC original.

---

## Palace status após MPL-2.2

```
provider: mempalace
drawers: 26
status: ok

Wings com diary:
  agent_dev       → room: diary (5 entries)
  agent_qa        → room: diary (5 entries)
  agent_architect → room: diary (5 entries)
  sim_session     → room: technical (2 entries, MPL-2.1)
```

---

## Token budget por agente

| Agente | Entries | ~Tokens | Budget |
|--------|---------|---------|--------|
| @dev | 5 | ~172 | ✅ ≤500 |
| @qa | 5 | ~157 | ✅ ≤500 |
| @architect | 5 | ~141 | ✅ ≤500 |

---

## Próximos passos

- Agentes devem escrever no diário ao final de cada story usando o snippet em `agent_diary_convention.md`
- MPL-2.3 (Squad Kaizen Pilot) pode começar — kaizen squad usa diário de @architect
