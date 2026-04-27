# MPL-2.1 — Hook AIOS Production Adoption

**Epic:** EPIC-MPL-001
**Status:** In Progress
**Criado em:** 2026-04-17
**Prioridade:** P0
**Estimativa:** M (4h)
**Executor:** @dev (Dex)
**Quality Gate:** @qa (Quinn)
**Source:** `possibilities/POSS-01-hooks-myaios.md`
**Depends On:** MPL-1.2 (hooks validados), MPL-2.6 (memory_layer disponível)

---

## Story

Como **operador do MyAIOS**,
quero **confirmar que os hooks MemPalace Stop e PreCompact funcionam em sessão Claude Code real**,
para que **contexto de decisões e código seja salvo automaticamente sem ação manual**.

## Estado pré-execução (já feito em MPL-1.2 + correções)

✅ Stop hook instalado em `MyAIOS/.claude/settings.local.json`
✅ PreCompact hook instalado em `MyAIOS/.claude/settings.local.json`
✅ Python path corrigido (venv por padrão)
✅ Loop prevention testado (stop_hook_active=true → {})
✅ Audit de overlap: coexiste com `squad-flow-stop.cjs` e `precompact-wrapper.cjs`

## Acceptance Criteria

- [ ] **AC1:** Palace de produção existe em `~/.mempalace/palace/` após primeira sessão real
- [ ] **AC2:** Log `~/.mempalace/hook_state/hook.log` contém ao menos 1 entrada `TRIGGERING SAVE` de sessão real (não de teste)
- [ ] **AC3:** Após sessão com ≥15 mensagens humanas no MyAIOS, palace tem drawers criados (verificar via `mempalace status`)
- [ ] **AC4:** `mempalace search "algum tópico discutido na sessão"` retorna resultado relevante
- [ ] **AC5:** PreCompact hook dispara antes de `/compact` sem travar (log confirma `PRE-COMPACT triggered`)
- [ ] **AC6:** Nenhum hook existente do AIOS foi quebrado (`squad-flow-stop.cjs` e `precompact-wrapper.cjs` continuam funcionando)
- [ ] **AC7:** Relatório `bmad/poc-results-mpl-2.1.md` com evidências de log, drawers criados e query result

## Como executar

### Pré-condição: reiniciar Claude Code no MyAIOS

Hooks só são carregados ao iniciar uma nova sessão. A sessão atual **não** tem os hooks ativos (foram instalados durante a sessão).

```bash
# 1. Encerrar esta sessão
# 2. Abrir nova sessão Claude Code no diretório MyAIOS
cd D:/Projetos/MyAIOS
claude
# 3. Trabalhar normalmente por pelo menos 15 mensagens
# 4. Verificar o log
cat ~/.mempalace/hook_state/hook.log | grep "TRIGGERING\|PRE-COMPACT"
# 5. Checar palace
mempalace --palace ~/.mempalace/palace status
# 6. Testar busca
mempalace --palace ~/.mempalace/palace search "tópico da sessão"
```

### Configuração adicional sugerida (MEMPAL_VERBOSE)

Para modo verbose durante teste (AI escreve diary no chat, mais visível):
```bash
export MEMPAL_VERBOSE=true
```

Para modo silencioso (produção normal — zero tokens extras):
```bash
unset MEMPAL_VERBOSE  # ou não definir
```

## Riscos

| Risco | Mitigação |
|-------|-----------|
| TRANSCRIPT_PATH vazio no Windows (path format) | Hook usa `dirname` — testar com primeira sessão real |
| Mine falha sem mempalace.yaml no transcript dir | Mine cria general room; aceitável para transcripts |
| PreCompact deadlock (issue upstream) | Monitorar log; se ocorrer, remover hook do settings.local.json |
| Timeout do hook em sessão longa | 30s timeout configurado; mine roda em background |

## Evidências esperadas no log

```
[HH:MM:SS] Session abc123: 15 exchanges, 15 since last save
[HH:MM:SS] TRIGGERING SAVE at exchange 15
[HH:MM:SS] PRE-COMPACT triggered for session abc123
```
