# POSS-02 — Agent Diaries para @dev / @qa / @architect

## O que é

Cada agente AIOS principal recebe seu próprio "diário" persistente em MemPalace, contendo padrões aprendidos, gotchas, decisões repetidas e lições. O diário acumula entre sessões e é consultado no início de cada nova invocação do agente.

## Por que faz sentido

Hoje, quando um agente AIOS termina uma story:
- Os aprendizados ficam apenas no `Dev Notes` da story
- Próxima invocação do mesmo agente começa do zero
- Padrões recorrentes (ex: "sempre verificar se settings.local.json existe") são re-descobertos cada vez

Com agent diaries, o `@dev` na próxima sessão lê seu próprio diário antes de começar, recuperando contexto técnico acumulado.

## Como funcionaria

```yaml
# .mempalace/agents/dev_diary.json
{
  "name": "dev",
  "focus": "code quality, story implementation, AIOS conventions",
  "diary_path": "~/.mempalace/agents/dev_diary.aaak"
}
```

Workflow no início de uma story:
```
1. @dev é invocado para implementar story XYZ
2. Hook do agente: mempalace_diary_read("dev", last_n=10)
3. Ler últimos 10 entries do diário
4. Aplicar contexto à story atual
5. Ao final: mempalace_diary_write("dev", "story XYZ|pattern|gotcha")
```

## Acceptance criteria (rascunho)

- [ ] AC1: Diretório `~/.mempalace/agents/` existe com 3 configs (dev, qa, architect)
- [ ] AC2: Agente `@dev` lê seu próprio diário no início de cada story
- [ ] AC3: Agente `@dev` escreve no diário ao completar story (success ou failure)
- [ ] AC4: Diary entries são em texto puro (NÃO usar AAAK por enquanto)
- [ ] AC5: Pelo menos 3 entries reais no diário do `@dev` após 1 semana de uso
- [ ] AC6: Demonstrar 1 caso onde diary lookup evitou re-trabalho
- [ ] AC7: Diary purge automático após 100 entries (FIFO)
- [ ] AC8: Não exceder 500 tokens de contexto adicionado ao @dev no startup

## Esforço

M — 1 dia (1 dia para 3 agentes + testes)

## Dependências

- POSS-01 (hooks instalados e funcionando)
- POSS-03 (Influencers POC validou MemPalace install)
- Acesso aos arquivos `.aiox-core/agents/*.md` para adicionar diary lookup

## Riscos específicos

| Risco | Mitigação |
|-------|-----------|
| Agentes ficarem "presos" em padrões antigos do diário | Purge FIFO + revisão semanal |
| Diary entries de baixa qualidade poluem contexto | Filtro: só salvar se story foi Done com PASS |
| Tokens adicionados excedem budget de startup | Limitar a 5 entries × 100 tokens cada = 500 max |
| Privacidade: diary contém código/decisões sensíveis | Local-only, gitignored |

## Decisão

**Recomendação:** GO em P1 (após POSS-01 e POSS-03 validados)

**Valor estratégico:** Memória cross-session por agente é o passo seguinte natural após hooks. Sem isso, MemPalace é só "save/recall" — com isso, vira inteligência acumulativa.
