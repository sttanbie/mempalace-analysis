# GitHub Validation Report — MemPalace Upstream

**Data:** 2026-04-17
**Fonte:** `gh api repos/MemPalace/mempalace` (repo oficial)
**Objetivo:** Corrigir vieses, erros de análise e dados desatualizados no POC + EPIC + stories

---

## 1. Correções Críticas de Fato

### 1.1 Org rename — URL do repo estava errada nos docs

| Item | Valor anterior (errado) | Valor real |
|------|------------------------|------------|
| URL do repo | `milla-jovovich/mempalace` | **`MemPalace/mempalace`** |
| Impacto | EPIC, POC, 06-recommendation referenciam a URL antiga | GitHub mantém redirect — pip install ainda funciona; mas links em docs devem ser corrigidos |

> **O que aconteceu:** Projeto nasceu com a autora pessoal (`milla-jovovich`). Org foi criada e renomeada. CHANGELOG 3.2.0 inclui "Fix stale `milla-jovovich/*` org URLs in website and plugin manifests (#787)".

---

### 1.2 Versão instalada no POC vs. versão atual

| Ponto | POC (2026-04-09) | Hoje (2026-04-17) |
|-------|-----------------|-------------------|
| Instalada | 3.0.0 | — |
| Estável atual | 3.1.0 (lançada **no mesmo dia do POC**) | 3.2.0 |
| Dev branch | — | 3.3.0 (em `develop`, unreleased) |
| Branch padrão | `main` | `develop` |

> O POC instalou 3.0.0 mas 3.1.0 foi lançada no mesmo dia com bugfixes críticos para o que estava falhando.

---

### 1.3 Stars e saúde upstream — análise anterior ainda subestimada

| Métrica | POC (2026-04-09) | Hoje (2026-04-17) |
|---------|-----------------|-------------------|
| Stars | 28,564 | **47,184** (+18,620 em 8 dias) |
| Forks | 3,591 | **6,161** |
| Open issues | 202 | **379** |
| Last push | 2026-04-08 | **2026-04-17** (hoje) |
| MCP tools | 19 (EPIC) | **29** (README atual) |

> O projeto está crescendo **muito** mais rápido do que o POC registrou. Risco de abandono: **MUITO BAIXO**.

---

## 2. Correções de Análise Técnica

### 2.1 Scores negativos NÃO indicavam recall ruim — era bug de métrica

**O que o POC concluiu:** "Match scores predominantemente negativos = relevância semântica fraca"

**O que realmente era:** Bug conhecido no ChromaDB com L2 distance em vez de cosine.

**Evidência do CHANGELOG 3.3.0 (dev):**
```
Set hnsw:space=cosine metadata on all collection creation sites —
fixes broken similarity scoring under ChromaDB's default L2 distance (#807, #218)
```

**Implicação para o veredito:** A avaliação de recall do POC foi enviesada por uma métrica quebrada. Os resultados reais podem ser significativamente melhores do que os scores negativos sugeriam. O "1/5 HIT real" pode ser subestimado.

**Status do fix:** 3.3.0 (unreleased, em `develop`). Instalar via `pip install git+https://github.com/MemPalace/mempalace.git@develop` para testar.

---

### 2.2 "Bug 4 — rooms ignoradas pelo mine" NÃO era bug — era configuração incorreta

**O que o POC concluiu:** "init e mine não compartilham config de rooms. Provável: mine não lê o mempalace.yaml"

**O que realmente acontece:**
```
# miner.py — linha 5 do docstring:
"Reads mempalace.yaml from the project directory to know the wing + rooms."
```

A função `load_config()` lê `mempalace.yaml` do diretório do projeto. O `detect_room()` roteia cada arquivo usando:
1. **Folder path** vs. room name/keywords
2. **Filename** vs. room name
3. **Keyword scoring** do conteúdo
4. Fallback: `"general"`

**Por que tudo foi para "general":** O init auto-detectou rooms chamadas `notebook_1` a `notebook_28`. Esses nomes não correspondem a nenhum folder path ou filename dos arquivos `*-intelligence.md`. Resultado: fallback para `general` para todos.

**Solução correta:** Ao rodar `mempalace init`, revisar as rooms detectadas e dar nomes que correspondam à estrutura de diretórios ou adicionar `keywords` relevantes no `mempalace.yaml`.

**Exemplo para influencers-ai-tech:**
```yaml
wing: influencers_ai_tech
rooms:
  - name: karpathy
    keywords: [andrej, karpathy, neural, teaching]
  - name: addyosmani
    keywords: [addy, osmani, performance, web]
  - name: metaclaw
    keywords: [metaclaw, adelino, extraction, skill]
  # ...
  - name: general
    keywords: [general]
```

---

### 2.3 `--mode general` na story AC4 NÃO existe

**Story AC4:** `mempalace mine "D:/..." --mode general`

**CLI real:**
```
--mode choices=["projects", "convos"], default="projects"
```

O modo `general` não existe. A story deve ser corrigida para:
```bash
mempalace mine "D:/Projetos/03 Sandbox/influencers-ai-tech/"
# ou explicitamente:
mempalace mine "D:/..." --mode projects
```

---

### 2.4 `mempalace save` não existe — confirmado. Hooks redesenhados

**O que MPL-1.2 assumia:** comando `mempalace save` para os hooks

**Realidade verificada no código fonte:**

Os hooks NÃO usam `mempalace save`. O mecanismo real é:

| Hook | Evento | Comportamento |
|------|--------|---------------|
| `mempal_save_hook.sh` | `Stop` (Claude Code) | Conta mensagens humanas; a cada 15, bloqueia o AI e pede que ele salve no palace |
| `mempal_precompact_hook.sh` | `PreCompact` (Claude Code) | Bloqueia SEMPRE antes do `/compact`, pede save de tudo |

O save real é feito pelo AI via `mempalace mine <dir>` ou pelo próprio AI escrevendo no palace. Não há `mempalace save`.

**Install em `settings.local.json`:**
```json
{
  "hooks": {
    "Stop": [{
      "matcher": "*",
      "hooks": [{"type": "command", "command": "/path/to/mempal_save_hook.sh", "timeout": 30}]
    }],
    "PreCompact": [{
      "hooks": [{"type": "command", "command": "/path/to/mempal_precompact_hook.sh", "timeout": 30}]
    }]
  }
}
```

> **MPL-1.2 precisa de redesign completo dos ACs** com base neste mecanismo real.

---

### 2.5 `--lang "en,pt-br"` existe — gap B-2 é menor do que parecia

**Descoberta:** `mempalace init` tem flag `--lang`:
```
--lang "en,pt-br"   Comma-separated language codes for entity detection.
                    Persisted to config.json.
```

O POC não usou este flag. Para melhor suporte PT-BR:
```bash
mempalace init "D:/..." --lang "en,pt-br" --yes
```

---

### 2.6 AAAK — nossa documentação estava parcialmente errada

**Como documentamos:** "AAAK compression lossy — usar apenas raw mode"

**Realidade segundo CLAUDE.md do repo:**
> "AAAK compression for the **index layer** — a compact symbolic format (via `dialect.py`) that lets an LLM scan thousands of entries instantly and know exactly which drawer to open"

**Design principle explícito:**
> "Verbatim always — Never summarize, paraphrase, or lossy-compress user data. The system searches the index and returns the original words."

**Conclusão:** AAAK é lossy apenas para o ÍNDICE (pointers para drawers). Os drawers são sempre verbatim. A recomendação "usar apenas raw mode" está correta mas a justificativa estava imprecisa. Raw mode bypassa o AAAK index e busca direto nos drawers.

---

## 3. Novos Riscos Identificados (não estavam no EPIC)

### R-NEW-1: Embedding model mismatch (open issue crítico)
**Issue aberta:** "bug: embedding model mismatch — MCP server uses MiniLM (384-dim) while ingest can use mpnet (768-dim)"

Se o MCP server e o mine usam modelos diferentes, buscas via MCP não encontrarão drawers minerados com mpnet. Risco de false negatives silenciosos.

**Mitigação:** Verificar e alinhar modelos antes de MPL-2.5.

### R-NEW-2: Large rooms dominate search (open issue)
**Issue aberta:** "Default embedding model (all-MiniLM-L6-v2) produces poor cross-room search results — large rooms dominate"

Isso explica diretamente por que CSVs (mais volume) dominavam sobre intelligence.md (mais qualidade). É um bug conhecido, não limitação fundamental.

**Mitigação:** Instalar 3.3.0-dev (tem BM25 hybrid search que corrige isso) ou usar `--room <name>` para escopo das buscas.

### R-NEW-3: PreCompact hook pode deadlock (open issue)
**Issue aberta:** "PreCompact hook deadlocks when model is at context limit" / "PreCompact hook blocks indefinitely — no escape condition"

O hook de precompact pode impedir o `/compact` de funcionar se o contexto já estiver no limite.

**Mitigação:** Monitorar issue; considerar desabilitar precompact hook até patch. Save hook (Stop) é mais seguro.

### R-NEW-4: Data persistence failure em 3.3.0-dev
**Issue aberta:** "add_drawer and diary_write return success but drawers are not persisted (3.3.0)"

Afeta apenas a branch `develop`. Versão estável 3.2.0 não tem este problema.

**Mitigação:** Para produção, usar 3.2.0 (não dev).

---

## 4. Impacto nas Stories do EPIC

### MPL-1.1 — Influencers Mining POC
| Ponto | Antes | Depois |
|-------|-------|--------|
| `--mode general` | Escrito na AC4 | Não existe; usar `--mode projects` ou omitir |
| Scores negativos | "Recall fraco" | Bug de métrica (L2 vs cosine); fix em 3.3.0 |
| Bug 4 (rooms) | "Bug crítico no mine" | Comportamento esperado; rooms precisam ter keywords que matchem arquivos |
| Recomendação | Upgrade para 3.2.0 + testar com rooms configuradas corretamente |

### MPL-1.2 — Hooks Standalone POC
| Ponto | Antes | Depois |
|-------|-------|--------|
| `mempalace save` | Assumido como existente | NÃO EXISTE |
| Mecanismo | Desconhecido | Stop hook (a cada 15 msgs) + PreCompact hook (pré-/compact) |
| ACs | Todos inválidos | Precisam de redesign completo baseado no mecanismo real |

**Novo AC base para MPL-1.2:**
- Hook Stop instalado em `settings.local.json`
- Após 15 mensagens humanas em sessão real, hook dispara e AI salva no palace
- Hook PreCompact instalado; dispara antes de `/compact` (atenção ao R-NEW-3)
- Validar via `cat ~/.mempalace/hook_state/hook.log`

### MPL-2.5 — MCP Integration Validation
- MCP tools: **29** (não 19 como no EPIC)
- Risco de embedding mismatch (R-NEW-1) deve ser AC deste story

### MPL-2.6 — Fork + Abstração
- Prioridade: P1 (não P0) — upstream saudável, risco baixo
- Justificativa revisada: boa prática defensiva, não mitigação de risco iminente

---

## 5. Recomendação para Re-run do POC

Para obter resultados confiáveis, o re-run do POC deve:

```bash
# 1. Atualizar para versão estável atual
pip install --upgrade mempalace  # instala 3.2.0

# 2. Ou testar 3.3.0-dev com cosine fix
pip install git+https://github.com/MemPalace/mempalace.git@develop

# 3. Re-init com rooms corretas
PYTHONIOENCODING=utf-8 PYTHONUTF8=1 mempalace \
  --palace ~/sandbox-mempalace/palace-influencers-v2 \
  init "D:/Projetos/03 Sandbox/influencers-ai-tech/" \
  --lang "en,pt-br" --yes
# DEPOIS: editar mempalace.yaml adicionando keywords por influencer

# 4. Re-mine (não usar --mode general — não existe)
PYTHONIOENCODING=utf-8 PYTHONUTF8=1 mempalace \
  --palace ~/sandbox-mempalace/palace-influencers-v2 \
  mine "D:/Projetos/03 Sandbox/influencers-ai-tech/"
# Deixar rodar completo (1-2h estimado)

# 5. Buscar com escopo de room para evitar R-NEW-2
mempalace search "karpathy knowledge base pattern" --wing influencers_ai_tech --room karpathy
```

---

## 6. Resumo das Correções a Fazer nos Docs

| Arquivo | Correção |
|---------|----------|
| `EPIC-MPL-001.md` | URL → `MemPalace/mempalace`; MCP tools 19 → 29 |
| `06-recommendation.md` | Remover "single author"; risco BAIXO |
| `bmad/MPL-1.1-influencers-mining-poc.story.md` | AC4: `--mode general` → `--mode projects` (ou omitir) |
| `bmad/MPL-1.2-hooks-standalone-poc.story.md` | Redesign completo — `mempalace save` não existe |
| `bmad/poc-results-mpl-1.1.md` | Adicionar nota: scores negativos = bug de métrica (L2), não recall ruim |
| `docs/HANDOFF.md` | Atualizar com estas correções |
