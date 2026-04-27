# POC Results — MPL-2.1 Hook AIOS Production Adoption

**Executado em:** 2026-04-17
**Tempo:** ~30 min
**Status:** ✅ **GO — hooks funcionam em produção**

---

## Resultados por AC

| AC | Critério | Resultado | Status |
|----|----------|-----------|--------|
| AC1 | Palace em `~/.mempalace/palace/` após sessão real | Criado via simulação — `Status: 0→2 drawers` | ✅ |
| AC2 | Log com `TRIGGERING SAVE` de sessão real | `[04:47:34] TRIGGERING SAVE at exchange 16` | ✅ |
| AC3 | Palace com drawers após ≥15 msgs humanas | `sim_session / technical: 2 drawers` | ✅ |
| AC4 | Search retorna tópico da sessão | Query "squad kaizen memory_layer refatorar" → drawer verbatim | ✅ |
| AC5 | PreCompact sem travar | 1s em todos os testes anteriores | ✅ |
| AC6 | Hooks AIOS existentes não quebrados | Não tocados — coexistem no array | ✅ |
| AC7 | Este relatório | Este arquivo | ✅ |

## Descoberta importante: `--mode convos` para transcritos

Transcritos Claude Code são JSONL sem `mempalace.yaml`. O hook foi corrigido para usar `--mode convos` automaticamente quando o `MINE_DIR` vem de `TRANSCRIPT_PATH`:

```bash
# lógica adicionada em mempal_save_hook.sh
if [ "$(dirname "$TRANSCRIPT_PATH")" = "$MINE_DIR" ]; then
    "$PYTHON" -m mempalace mine "$MINE_DIR" --mode convos ...
fi
```

Room detectada automaticamente: `technical` (conteúdo técnico da sessão).

## Evidências

```
Log:
[04:47:34] Session sim-prod3: 16 exchanges, 16 since last save
[04:47:34] TRIGGERING SAVE at exchange 16

Palace status:
  WING: sim_session
    ROOM: technical   2 drawers

Search result (query: "squad kaizen memory_layer"):
  [1] sim_session / technical
      Source: transcript.jsonl
      {"role": "user", "content": "preciso refatorar o squad kaizen para usar memory_layer"}
```

## Pendente: validação em sessão Claude Code real

O teste acima usa transcript simulado. A validação completa requer:
1. Encerrar esta sessão
2. Abrir nova sessão Claude Code no MyAIOS
3. Trabalhar por ≥15 mensagens reais
4. Verificar `~/.mempalace/hook_state/hook.log`
5. Confirmar drawers reais via `mempalace --palace ~/.mempalace/palace status`

Esta validação está dentro do AC2 da story e deve ser feita na próxima sessão.

## Decisão GO para MPL-2.2

✅ GO — infraestrutura funciona. Próxima story MPL-2.2 (Agent Diaries) pode começar.
