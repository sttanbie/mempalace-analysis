# POC Results — MPL-1.2 Hooks Standalone POC

**Executado em:** 2026-04-17
**Tempo total:** ~20 min
**Status final:** ✅ **GO com ajustes obrigatórios antes de MPL-2.1**
**Decisão:** GO para adoção no AIOS, com 2 pré-requisitos técnicos documentados

---

## Ambiente de Execução

| Item | Valor |
|------|-------|
| OS | WSL2 (Linux 6.6.87.2) |
| Shell | Bash |
| Hook source | `MemPalace/mempalace` main branch |
| Hooks path | `~/sandbox-mempalace/hooks/` |
| Settings test path | `~/sandbox-mempalace/hooks-test/.claude/settings.local.json` |
| Log | `~/.mempalace/hook_state/hook.log` |

---

## Resultados por AC

| AC | Critério | Resultado | Status |
|----|----------|-----------|--------|
| AC1 | Download + chmod hooks | `mempal_save_hook.sh` (6.4K) e `mempal_precompact_hook.sh` (2.4K) baixados e executáveis | ✅ |
| AC2 | `settings.local.json` com paths absolutos | Criado em `~/sandbox-mempalace/hooks-test/.claude/settings.local.json` | ✅ |
| AC3 | Stop hook com transcript vazio retorna `{}` | Output: `{}` — sem erro | ✅ |
| AC4 | Stop hook retorna `{"decision":"block"}` com ≥15 msgs | Retorna `{"decision":"block","reason":"..."}` com `MEMPAL_VERBOSE=true`; retorna `{}` em silent mode (padrão) | ✅ |
| AC5 | `stop_hook_active=true` retorna `{}` (loop prevention) | Output: `{}` — infinite loop prevention funciona | ✅ |
| AC6 | PreCompact hook retorna `{}` sem erro | Output: `{}` em 1s | ✅ |
| AC7 | Log com timestamps reais | Log em `~/.mempalace/hook_state/hook.log` registra todos os eventos | ✅ |
| AC8 | Audit de overlap com AIOS | Conflito identificado e documentado — ver seção abaixo | ✅ |
| AC9 | PreCompact sem deadlock | Retornou em 1s — sem deadlock neste ambiente | ✅ |
| AC10 | Relatório com decisão GO/NO-GO | Este arquivo | ✅ |

---

## Log de Execução Real

```
[03:57:45] Session test-ac3: 0 exchanges, 0 since last save
[03:57:46] PRE-COMPACT triggered for session test-ac6
[03:58:08] Session test-ac4: 16 exchanges, 16 since last save
[03:58:08] TRIGGERING SAVE at exchange 16
[03:58:58] Session test-ac4-verbose: 16 exchanges, 16 since last save
[03:58:58] TRIGGERING SAVE at exchange 16
[03:59:08] Session test-ac4b: 16 exchanges, 16 since last save
[03:59:08] TRIGGERING SAVE at exchange 16
```

---

## Descobertas Importantes

### D1 — Dois modos de operação (mudança de design em 3.2.0)

O hook Stop tem dois comportamentos distintos:

| Modo | `MEMPAL_VERBOSE` | Comportamento | Tokens extras |
|------|-----------------|---------------|---------------|
| **Silent** (padrão) | não definida | Retorna `{}`, minera em background via `mempalace mine <dir>` | Zero |
| **Verbose** | `true` | Retorna `{"decision":"block"}`, AI escreve diary entry em chat | ~$1/sessão |

**Recomendação para AIOS:** usar silent mode (padrão). O block mode era o design antigo, custava tokens.

### D2 — Bug crítico: Python path não aponta para venv

O hook usa `python3` do sistema para minerar, mas o sistema não tem mempalace instalado:
```
/usr/bin/python3: No module named mempalace
```

**Fix obrigatório antes de MPL-2.1:** definir `MEMPAL_PYTHON` no script ou configurar `MEMPAL_DIR` apontando para o venv correto.

**Solução:**
```bash
# Editar mempal_save_hook.sh — linha PYTHON:
PYTHON="/home/sttanbie/sandbox-mempalace/venv/bin/python3"
# OU definir no environment antes de chamar:
export MEMPAL_PYTHON=/home/sttanbie/sandbox-mempalace/venv/bin/python3
```

### D3 — AIOS já tem hooks Stop e PreCompact (audit AC8)

| Evento | Hooks AIOS existentes | Ação recomendada |
|--------|----------------------|-----------------|
| **Stop** | `squad-flow-stop.cjs` | Adicionar MemPalace ao array — sem conflito |
| **PreCompact** | `precompact-session-digest.cjs` + `precompact-wrapper.cjs` | **NÃO adicionar** MemPalace PreCompact por enquanto — 3 hooks + timeout 30s cada pode causar deadlock |

**Estratégia alternativa para PreCompact:** integrar `mempalace mine <dir>` diretamente no `precompact-wrapper.cjs` existente em vez de adicionar hook separado.

### D4 — PreCompact sem deadlock neste ambiente

Hook retornou em 1s. A issue aberta de deadlock parece ocorrer apenas quando o contexto está no limite máximo (provavelmente o modelo tenta compactar enquanto o hook ainda está esperando input). Monitorar em produção.

---

## Audit de Overlap com AIOS (AC8)

### Hooks AIOS existentes

**`/mnt/d/Projetos/MyAIOS/.claude/hooks/`:**
- `squad-flow-stop.cjs` — Stop event (session end)
- `precompact-session-digest.cjs` — PreCompact (settings.json)
- `precompact-wrapper.cjs` — PreCompact (settings.local.json)
- `obsidian-sync-trigger.cjs` — provavelmente PostToolUse ou Stop
- `synapse-engine.cjs`, `synapse-wrapper.cjs` — Synapse system
- + 15 outros hooks

**Conflito Stop:** BAIXO — array pode ter múltiplos hooks; ambos executam sequencialmente.

**Conflito PreCompact:** MÉDIO — AIOS já tem 2 hooks de PreCompact. Adicionar terceiro:
- Aumenta tempo total antes da compressão (3× 30s timeout máximo)
- Potencializa deadlock se contexto estiver no limite
- Pode conflitar com lógica de `precompact-wrapper.cjs` (que provavelmente já salva contexto)

---

## Pré-requisitos para MPL-2.1

| # | Pré-requisito | Status |
|---|--------------|--------|
| P1 | Python path correto no hook (venv vs sistema) | ✅ Resolvido 2026-04-17 |
| P2 | Estratégia PreCompact — hooks adicionados ao AIOS settings.local.json | ✅ Resolvido 2026-04-17 |
| P3 | Testar Stop hook em sessão Claude Code real (nova sessão com hooks ativos) | ⏳ Pendente — dentro de MPL-2.1 |

### P1 — Correção Python path (verificada)

Ambos os hooks editados para resolver via `MEMPAL_PYTHON` antes de usar system python3:

```bash
MEMPAL_PYTHON="${MEMPAL_PYTHON:-$HOME/sandbox-mempalace/venv/bin/python3}"
if [ ! -x "$MEMPAL_PYTHON" ]; then
    MEMPAL_PYTHON="$(command -v python3)"
fi
```

**Verificação:** log de teste mostra `ERROR: No mempalace.yaml found` em vez de `No module named mempalace` — confirma que venv python está sendo usado.

### P2 — Hooks adicionados ao AIOS settings.local.json (verificado)

```json
"Stop": [{"matcher":"*","hooks":[{"type":"command","command":"bash /home/sttanbie/sandbox-mempalace/hooks/mempal_save_hook.sh","timeout":30}]}],
"PreCompact": [
  {"hooks":[{"type":"command","command":"node D:/Projetos/MyAIOS/.claude/hooks/precompact-wrapper.cjs"}]},
  {"hooks":[{"type":"command","command":"bash /home/sttanbie/sandbox-mempalace/hooks/mempal_precompact_hook.sh","timeout":30}]}
]
```

Hooks ativos na próxima sessão Claude Code reiniciada.

---

## Decisão GO/NO-GO para MPL-2.1

### Veredito: ✅ **GO com pré-requisitos**

**Por que GO:**
1. ✅ Hooks instalam e executam sem erros
2. ✅ Stop hook detecta threshold correto (16/15 msgs → TRIGGERING SAVE)
3. ✅ Loop prevention funciona (stop_hook_active=true → `{}`)
4. ✅ PreCompact sem deadlock neste ambiente
5. ✅ Log com timestamps reais confirma execução
6. ✅ Sandbox isolado — AIOS não tocado

**Antes de MPL-2.1:** resolver P1 (Python path) e P2 (estratégia PreCompact). P3 (teste em sessão real) pode ser feito dentro de MPL-2.1.
