# MemPalace Analysis — Sandbox

**Repo upstream:** https://github.com/MemPalace/mempalace
**Versão estável atual:** 3.2.0 | Dev: 3.3.0 (`develop`)
**Análise iniciada:** 2026-04-08 | **EPIC fechado:** 2026-04-17 | **Última atualização:** 2026-05-07
**Status:** ✅ EPIC-MPL-001 COMPLETO — 4 sprints, 15 stories Done, 3 projetos com staging validado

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

## Resultado final

| Sprint | Stories | Status |
|--------|---------|--------|
| Sprint 1 (POC) | MPL-1.0a, 1.1, 1.2 | ✅ Done |
| Sprint 2 (AIOS Core) | MPL-2.1, 2.2, 2.3, 2.4, 2.5, 2.6 | ✅ Done |
| Sprint 3 (Projetos) | MPL-3.1, 3.2, 3.3, 3.4 | ✅ Done |
| Sprint 4 (Produto) | MPL-4.1, 4.2, 4.3 | ✅ Done |

### Métricas chave

| Métrica | Valor |
|---------|-------|
| Install WSL nativo | ✅ MemPalace 3.2.0, sem erros |
| Upstream health | ✅ 47k stars, 13 contribs, 1 commit/dia |
| Mining completo | ✅ 487 arquivos, 9.185 drawers, 37 rooms, 72MB |
| Recall 13 queries | ✅ 12/13 (92%) — threshold ≥10/13 superado |
| PT-BR recall | ✅ Scores 0.404 e 0.303 no top-1 |
| Testes | ✅ KIA 5/5, Oasis 5/5, memory_layer 25/25 |
| Palaces criados | 5 (produção, scalper, $100M, corporate-os, kia-test) |
| Total drawers | 1.081+ em produção |

---

## Correções técnicas importantes (2026-04-17)

- URL correta do repo: `MemPalace/mempalace` (não `milla-jovovich`)
- Scores negativos no POC = bug de métrica L2 vs cosine → fix em 3.3.0
- "Bug 4 rooms" = não era bug; mine lê `mempalace.yaml`, rooms precisam de keywords corretas
- `--mode general` não existe; usar `--mode projects` ou omitir
- `mempalace save` não existe; hooks usam eventos Stop/PreCompact

Ver detalhes: `bmad/github-validation-report.md`

---

## Para ativar em produção

```bash
# kia-v2/.env
MEMPALACE_ENABLED=true

# oasis-outbound/backend/.env
MEMPALACE_ENABLED=true
MEMPALACE_OASIS_PALACE=~/.mempalace/palace-oasis
```

## Referências

- Repo upstream: `https://github.com/MemPalace/mempalace`
- Fork: `https://github.com/sttanbie/mempalace-fork` (branch `sttan-main`)
- memory_layer package: `MyAIOS/packages/memory_layer/`
- Docs oficiais: `https://mempalaceofficial.com`
