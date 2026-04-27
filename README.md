# MemPalace Analysis — Sandbox

**Repo upstream:** https://github.com/MemPalace/mempalace
**Versão estável atual:** 3.2.0 | Dev: 3.3.0 (`develop`)
**Análise iniciada:** 2026-04-08 | **Sprint 1 fechado:** 2026-04-17 | **Última atualização:** 2026-04-17
**Status:** ✅ Sprint 2 em andamento — MPL-2.6 Done · MPL-2.1 Done · Próxima: MPL-2.2

---

## O que é este projeto

Sandbox de análise e validação para decisão de adoção do MemPalace como camada de memória semântica persistente no ecossistema Sttan. Não é produção. Artefatos aprovados migram para `MyAIOS/docs/stories/`.

## O que é MemPalace

Sistema de memória local-first em Python: ChromaDB + SQLite, arquitetura Wings → Rooms → Drawers, 29 MCP tools, 2 hooks Claude Code (Stop + PreCompact), knowledge graph temporal, zero API calls, MIT.

**Benchmarks (raw mode, sem LLM):** 96.6% R@5 no LongMemEval · 92.9% ConvoMem · 80.3% MemBench.

---

## Estrutura do projeto

```
mempalace-analysis/
├── README.md                          # este arquivo
├── PROMPT-CLAUDE-CONTINUAR-SERVICO.md # prompt de continuação
├── 01-overview.md                     # O que é MemPalace, features, tech stack
├── 02-value-myaios-core.md            # Valor para o framework core
├── 03-value-per-project.md            # Valor por projeto ativo
├── 04-value-per-squad.md              # Valor por squad
├── 05-risks-conflicts.md              # Riscos, conflitos, o que NÃO adotar
├── 06-recommendation.md               # Priorização P0-P3 (upstream corrigido 2026-04-17)
├── docs/
│   ├── HANDOFF.md                     # Estado atual da sessão
│   └── requirements/
│       ├── README.md                  # PRD executive summary
│       ├── functional.md              # Functional requirements (FRs)
│       ├── non-functional.md          # Non-functional requirements (NFRs)
│       └── constraints.md             # Restrições e decisões de escopo
├── bmad/
│   ├── EPIC-MPL-001.md               # Epic principal (sandbox — pendente promoção)
│   ├── MPL-1.0a-alternatives-comparison.md
│   ├── MPL-1.1-influencers-mining-poc.story.md
│   ├── MPL-1.2-hooks-standalone-poc.story.md (ACs pendentes redesign)
│   ├── MPL-2.6-fork-abstraction-migration-path.story.md
│   ├── poc-results-mpl-1.1.md        # Resultado do POC (2026-04-09)
│   ├── kaizen-validation-report.md   # Validação kaizen squad (2026-04-08)
│   └── github-validation-report.md  # Correções upstream (2026-04-17)
└── possibilities/
    └── POSS-01..10.md                # 10 possibilidades mapeadas
```

---

## Decisão: ✅ GO para Sprint 2

| Item | Status |
|------|--------|
| Install WSL nativo | ✅ Mempalace 3.2.0, sem erros |
| Upstream health | ✅ 47k stars, 13 contribs, 1 commit/dia |
| Mining completo | ✅ 487 arquivos, 9.185 drawers, 37 rooms, 72MB |
| Recall 13 queries | ✅ 12/13 (92%) — threshold ≥10/13 superado |
| PT-BR recall | ✅ Scores 0.404 e 0.303 no top-1 |
| Hooks instalados | ✅ Stop + PreCompact no AIOS settings.local.json |
| Python path | ✅ Venv usado por padrão nos hooks |
| Sprint 1 gate | ✅ Fechado — MPL-1.1 Done, MPL-1.2 Done |

---

## Correções técnicas importantes (2026-04-17)

- URL correta do repo: `MemPalace/mempalace` (não `milla-jovovich`)
- Scores negativos no POC = bug de métrica L2 vs cosine → fix em 3.3.0
- "Bug 4 rooms" = não era bug; mine lê `mempalace.yaml`, rooms precisam de keywords corretas
- `--mode general` não existe; usar `--mode projects` ou omitir
- `mempalace save` não existe; hooks usam eventos Stop/PreCompact

Ver detalhes: `bmad/github-validation-report.md`

---

## Como continuar

Ler em ordem: `docs/HANDOFF.md` → `bmad/poc-results-mpl-1.1.md` → `bmad/github-validation-report.md`

Próxima ação concreta: `PROMPT-CLAUDE-CONTINUAR-SERVICO.md`
