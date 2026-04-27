# POSS-01 — Hooks save + precompact no MyAIOS

## O que é

Adotar os 2 hooks nativos do MemPalace no MyAIOS:
- `save_hook` — dispara a cada 15 mensagens humanas, força o AI a salvar topics/decisions
- `precompact_hook` — dispara antes de context compaction, salva tudo antes de perder

Configuração via `.claude/settings.local.json` apontando para shell scripts.

## Por que faz sentido

| Dor atual | Como o hook resolve |
|-----------|---------------------|
| `/compact` é manual, depende do usuário lembrar | precompact_hook automatiza |
| Session-log é append manual ao fim da sessão | save_hook captura em tempo real |
| Decisões importantes se perdem entre sessões | Ambos os hooks persistem em ChromaDB |

## Como funcionaria

```json
// .claude/settings.local.json
{
  "hooks": {
    "stop": [
      {
        "type": "command",
        "command": "bash ~/.claude/hooks/mempalace-save.sh",
        "timeout": 30000
      }
    ],
    "preCompact": [
      {
        "type": "command",
        "command": "bash ~/.claude/hooks/mempalace-precompact.sh",
        "timeout": 30000
      }
    ]
  }
}
```

## Acceptance criteria (rascunho)

- [ ] AC1: `pip install mempalace` em venv isolado funciona em Windows nativo
- [ ] AC2: `~/.claude/hooks/mempalace-save.sh` existe e é executável via Git Bash
- [ ] AC3: Hook save dispara após 15 mensagens humanas (verificar via debug)
- [ ] AC4: Hook precompact dispara antes de `/compact` e salva estado em ChromaDB
- [ ] AC5: NÃO conflita com hook AIOS existente (`.claude/hooks/obsidian-sync-trigger.cjs`)
- [ ] AC6: Memória salva é recuperável via `mempalace search "tópico X"`
- [ ] AC7: Documentação em `docs/HANDOFF.md` explica como rodar/desabilitar
- [ ] AC8: Rollback possível removendo apenas as entradas em settings.local.json

## Esforço

S — 4h (incluindo setup do venv + teste)

## Dependências

- Python 3.9+ funcionando no Windows
- ChromaDB instalável sem build tools complexos
- Git Bash funcional (já confirmado)
- Verificar overlap com `.claude/hooks/obsidian-sync-trigger.cjs` (já existe)

## Riscos específicos

| Risco | Mitigação |
|-------|-----------|
| ChromaDB requer C++ build tools no Windows | Plano B: rodar em WSL |
| Hook quebra workflow se script falhar | Timeout 30s + try/catch + fail-silent |
| Conflito com obsidian-sync-trigger.cjs | Testar em ordem de execução; documentar |
| `~/.mempalace` é destrutivo se init no lugar errado | Init em path explícito por projeto |

## Decisão

**Recomendação:** GO se POSS-03 (Influencers POC) validar a instalação do MemPalace primeiro.

**Status:** Aguardando POSS-03
