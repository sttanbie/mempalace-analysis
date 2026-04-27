# MPL-1.2 — Hooks Standalone POC (Stop + PreCompact)

**Epic:** EPIC-MPL-001
**Status:** Ready (redesign 2026-04-17 — ACs reescritos; `mempalace save` não existe)
**Criado por:** @sm (River) | **Redesign:** @architect (Claude)
**Prioridade:** P0
**Estimativa:** S (4h)
**Executor:** @dev (Dex)
**Quality Gate:** @qa (Quinn)
**Source:** `possibilities/POSS-01-hooks-myaios.md`
**Depends On:** MPL-1.1 (venv funcional em `~/sandbox-mempalace/venv/`)

---

## Story

Como **operador do MyAIOS**,
quero **validar que os hooks Stop e PreCompact do MemPalace instalam e disparam corretamente em sandbox isolado**,
para que **possamos adotá-los no AIOS principal sem risco de quebrar o protocolo de memória existente**.

## Contexto Técnico

### Mecânica real dos hooks (verificada no repo upstream 2026-04-17)

`mempalace save` **NÃO EXISTE** na CLI. Os hooks são scripts bash independentes que se integram
ao Claude Code via eventos `Stop` e `PreCompact` no `settings.local.json`.

| Hook | Arquivo | Evento Claude Code | Comportamento |
|------|---------|-------------------|---------------|
| Save | `mempal_save_hook.sh` | `Stop` | Conta msgs humanas no transcript JSONL; a cada N (padrão 15) retorna `{"decision":"block","reason":"..."}` para forçar o AI a salvar |
| PreCompact | `mempal_precompact_hook.sh` | `PreCompact` | Retorna `{}` (não bloqueia por padrão na versão atual); loga o evento |

**Fluxo Stop hook:**
```
Stop event → hook lê transcript JSONL → conta human messages
→ se < 15 desde último save: echo {} (deixa AI parar)
→ se ≥ 15: echo {"decision":"block","reason":"..."} → AI faz save → tenta parar novamente
→ stop_hook_active=true → hook retorna {} → AI para normalmente
```

**Log de diagnóstico:** `~/.mempalace/hook_state/hook.log`

### ⚠️ Risco conhecido (issue aberta upstream)

`PreCompact hook deadlocks when model is at context limit` — o hook pode impedir `/compact`
de executar se o contexto já estiver no limite. Monitorar com cautela; se ocorrer, desabilitar
o PreCompact hook e usar apenas o Stop hook.

### Por que sandbox isolado

O AIOS principal pode ter hooks existentes em `.claude/hooks/`. Adoção direta pode gerar
conflito de execução. Este POC valida em sandbox antes de tocar produção.

---

## Acceptance Criteria

- [ ] **AC1:** Scripts dos hooks baixados para `~/sandbox-mempalace/hooks/`:
  - `mempal_save_hook.sh` (de `hooks/mempal_save_hook.sh` no repo `MemPalace/mempalace`)
  - `mempal_precompact_hook.sh`
  - `chmod +x` em ambos

- [ ] **AC2:** Arquivo `~/sandbox-mempalace/hooks-test/.claude/settings.local.json` criado com:
  ```json
  {
    "hooks": {
      "Stop": [{
        "matcher": "*",
        "hooks": [{
          "type": "command",
          "command": "/home/<user>/sandbox-mempalace/hooks/mempal_save_hook.sh",
          "timeout": 30
        }]
      }],
      "PreCompact": [{
        "hooks": [{
          "type": "command",
          "command": "/home/<user>/sandbox-mempalace/hooks/mempal_precompact_hook.sh",
          "timeout": 30
        }]
      }]
    }
  }
  ```

- [ ] **AC3:** Stop hook dispara sem erro quando invocado manualmente com JSON simulado:
  ```bash
  echo '{"session_id":"test123","stop_hook_active":false,"transcript_path":""}' \
    | ~/sandbox-mempalace/hooks/mempal_save_hook.sh
  # Resultado esperado: echo {} (menos de 15 msgs)
  ```

- [ ] **AC4:** Stop hook retorna `{"decision":"block",...}` quando contador ≥ SAVE_INTERVAL:
  ```bash
  # Criar transcript JSONL de teste com 16 msgs humanas
  # Invocar hook com path do transcript simulado
  # Verificar: output contém "decision":"block"
  ```

- [ ] **AC5:** Após hook disparar em AC4, segunda invocação com `stop_hook_active=true` retorna `{}`:
  ```bash
  echo '{"session_id":"test123","stop_hook_active":true,"transcript_path":""}' \
    | ~/sandbox-mempalace/hooks/mempal_save_hook.sh
  # Resultado esperado: {} — loop prevention funciona
  ```

- [ ] **AC6:** PreCompact hook invocado manualmente retorna `{}` sem erro:
  ```bash
  echo '{"session_id":"test123"}' \
    | ~/sandbox-mempalace/hooks/mempal_precompact_hook.sh
  # Resultado esperado: {} e log registrado
  ```

- [ ] **AC7:** Log em `~/.mempalace/hook_state/hook.log` registra execução dos hooks (timestamps reais)

- [ ] **AC8:** Audit de overlap com hooks AIOS existentes documentado:
  - Listar: `ls /mnt/d/Projetos/MyAIOS/.claude/hooks/ 2>/dev/null`
  - Verificar `settings.json` do AIOS por hooks Stop/PreCompact existentes
  - Documentar: há conflito? qual ordem de execução?

- [ ] **AC9:** ⚠️ Teste do deadlock do PreCompact documentado:
  - Invocar hook com contexto simulado grande
  - Verificar se retorna em <30s
  - Se travar: documentar e recomendar desabilitar PreCompact hook em produção

- [ ] **AC10:** Relatório `bmad/poc-results-mpl-1.2.md` com:
  - Output de cada AC (pass/fail)
  - Log sample de execução real
  - Resultado do audit de overlap
  - Resultado do teste de deadlock
  - Decisão GO/NO-GO para MPL-2.1

---

## Scope

### IN
- Download e setup dos hook scripts
- Validação de invocação manual (sem sessão Claude Code real necessária)
- Teste de loop prevention
- Audit de overlap com AIOS
- Relatório

### OUT
- Adoção no AIOS principal (MPL-2.1)
- Teste em sessão Claude Code real (requer nova sessão com hooks ativos)
- Modificação dos scripts upstream

---

## Riscos

| Risco | Mitigação |
|-------|-----------|
| R1: Python path no hook errado para WSL | Editar `PYTHON=$(command -v python3)` no script; verificar path no venv |
| R2: PreCompact deadlock (issue aberta) | AC9 testa isso; se confirmar, desabilitar e documentar |
| R3: Conflito com hooks AIOS existentes | AC8 mapeia conflitos antes de qualquer adoção |

---

## Dev Notes

### Download dos scripts
```bash
# Baixar diretamente do repo oficial
mkdir -p ~/sandbox-mempalace/hooks
curl -o ~/sandbox-mempalace/hooks/mempal_save_hook.sh \
  https://raw.githubusercontent.com/MemPalace/mempalace/main/hooks/mempal_save_hook.sh
curl -o ~/sandbox-mempalace/hooks/mempal_precompact_hook.sh \
  https://raw.githubusercontent.com/MemPalace/mempalace/main/hooks/mempal_precompact_hook.sh
chmod +x ~/sandbox-mempalace/hooks/mempal_save_hook.sh
chmod +x ~/sandbox-mempalace/hooks/mempal_precompact_hook.sh
```

### Transcript JSONL de teste para AC4
```bash
mkdir -p ~/sandbox-mempalace/hooks-test
# Criar 16 mensagens humanas simuladas
python3 -c "
import json
lines = []
for i in range(16):
    lines.append(json.dumps({'message': {'role': 'user', 'content': f'msg {i}'}}))
print('\n'.join(lines))
" > ~/sandbox-mempalace/hooks-test/test-transcript.jsonl

# Invocar com transcript simulado
SAVE_INTERVAL=15 echo '{"session_id":"test123","stop_hook_active":false,"transcript_path":"'$HOME'/sandbox-mempalace/hooks-test/test-transcript.jsonl"}' \
  | ~/sandbox-mempalace/hooks/mempal_save_hook.sh
```

### Critério GO/NO-GO

**GO se:**
- AC1-AC7 passam (scripts funcionam, log registra)
- AC8 audit não revela conflito bloqueante com AIOS
- AC9 PreCompact retorna em <30s (ou deadlock documentado com mitigação)

**NO-GO se:**
- Scripts não executam ou retornam erro em AC3-AC6
- AC8 revela conflito bloqueante sem mitigação clara
- PreCompact deadlock sem mitigação aceitável

---

## File List

- `~/sandbox-mempalace/hooks/mempal_save_hook.sh` (novo)
- `~/sandbox-mempalace/hooks/mempal_precompact_hook.sh` (novo)
- `~/sandbox-mempalace/hooks-test/.claude/settings.local.json` (novo)
- `~/sandbox-mempalace/hooks-test/test-transcript.jsonl` (gerado no teste)
- `~/.mempalace/hook_state/hook.log` (gerado pelos hooks)
- `bmad/poc-results-mpl-1.2.md` (novo)
- `bmad/hooks-overlap-audit.md` (novo)

## QA Criteria

@qa verifica:
1. AC2 settings.local.json usa paths absolutos (não `~`)
2. AC4 output realmente contém `"decision":"block"` (não simulado)
3. AC7 log tem timestamps reais (não fabricados)
4. AC8 audit inclui verificação de `settings.json` do AIOS, não só `hooks/`
5. AC10 relatório tem decisão GO/NO-GO com evidências de log
