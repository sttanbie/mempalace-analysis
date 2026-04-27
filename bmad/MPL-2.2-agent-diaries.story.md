# MPL-2.2 — Agent Diaries para @dev/@qa/@architect

**Epic:** EPIC-MPL-001
**Status:** In Progress
**Criado em:** 2026-04-17
**Prioridade:** P1
**Estimativa:** M (1 dia)
**Executor:** @dev (Dex)
**Source:** `possibilities/POSS-02-agent-diaries.md`
**Depends On:** MPL-2.1 (palace de produção existindo), MPL-2.6 (memory_layer disponível)

---

## Story

Como **agente AIOS (@dev, @qa, @architect)**,
quero **ler meu diário acumulado antes de começar uma story e escrever nele ao terminar**,
para que **padrões, gotchas e decisões não sejam re-descobertos a cada sessão**.

## Acceptance Criteria

- [ ] **AC1:** `~/.mempalace/agents/` com 3 configs (dev.json, qa.json, architect.json)
- [ ] **AC2:** `memory_layer.diary_write(agent, content)` salva entry no palace de produção
- [ ] **AC3:** `memory_layer.diary_read(agent, last_n=5)` retorna entries ordenados por filed_at desc
- [ ] **AC4:** Entries em texto puro — sem AAAK, sem compressão
- [ ] **AC5:** Pelo menos 3 entries bootstrap por agente (seed com aprendizados do Sprint 1+2)
- [ ] **AC6:** Demonstrar 1 caso real onde diary lookup evitaria re-trabalho
- [ ] **AC7:** Token budget validado: 5 entries × ≤100 tokens = ≤500 tokens no startup
- [ ] **AC8:** Snippet de integração documentado para agentes lerem o diário no início de story
- [ ] **AC9:** Relatório `bmad/poc-results-mpl-2.2.md` com evidências
