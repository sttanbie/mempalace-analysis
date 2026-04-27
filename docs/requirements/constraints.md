# Constraints & Scope Decisions — MemPalace Integration

**Versão:** 1.0 | **Data:** 2026-04-17

---

## Restrições técnicas

| ID | Restrição | Razão |
|----|-----------|-------|
| C-01 | MemPalace opera apenas em Python 3.9+; não instalar globalmente — sempre em venv isolado | Protege ambiente AIOS de conflitos de dependência |
| C-02 | AAAK compression não deve ser usada para conteúdo crítico | Lossy por design (index layer) — drawers são verbatim mas AAAK pode perder ponteiros |
| C-03 | `develop` branch do MemPalace não deve ser usada em produção | Tem issues abertas de data persistence failure (add_drawer retorna success sem persistir) |
| C-04 | PreCompact hook deve ser monitorado antes de adotar em produção | Issue aberta: deadlock quando contexto está no limite — pode impedir `/compact` |
| C-05 | Mining de projetos com >10 MB por arquivo é ignorado silenciosamente | Limite hardcoded em `miner.py` (MAX_FILE_SIZE = 10MB); PDFs grandes podem precisar de split prévio |

---

## Decisões de escopo (fora do escopo)

| Item | Razão | Alternativa se necessário |
|------|-------|---------------------------|
| AAAK compression para dados de produção | Lossy — viola princípio verbatim | Usar raw mode exclusivamente |
| Substituir MEMORY.md atual do MyAIOS | Funciona, é curado, risco de regressão alto | Complementar, não substituir |
| Plugin marketplace install global | Risco de breakage nos outros projetos | Venv isolado por projeto |
| Adoção big-bang em todos os squads | Sem validação incremental | Piloto kaizen primeiro (MPL-2.3) |
| Mem0 como provider | Exige LLM externo obrigatório — viola local-first | Letta como Plan B documentado |
| Sprint 4 (Corporate OS) sem gate estratégico | Decisão de produto não confirmada | Gate explícito: só executar Sprint 4 com confirmação de prioridade de produto |

---

## Decisões de arquitetura registradas

| Decisão | Rationale | Data |
|---------|-----------|------|
| MemPalace vs Letta: MemPalace escolhido | Hooks nativos + 29 MCP tools + 1 dia setup vs 3 dias wrappers. Letta como Plan B documentado | 2026-04-08 |
| Abstraction layer obrigatória (MPL-2.6) | Migration cost alto se MemPalace fizer breaking change major; boa prática Hexagonal Architecture | 2026-04-17 |
| MPL-2.6 prioridade P1 (não P0) | Upstream saudável (47k stars, ativo diariamente) — risco de abandono BAIXO; abstração é boa prática, não urgência | 2026-04-17 |
| Venv isolado, nunca global | Protege ambiente AIOS principal de conflito de dependências com chromadb/onnxruntime | 2026-04-08 |
