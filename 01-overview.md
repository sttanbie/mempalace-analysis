# 01 — MemPalace Overview

## Descrição

MemPalace é um sistema de memória para AI que armazena histórico de conversas e os torna pesquisáveis. A inovação central é tratar memória como um "palácio da memória grega" — organizando informação em estruturas hierárquicas (wings, rooms, halls) em vez de índices flat.

**Tagline do projeto:** *"The highest-scoring AI memory system ever benchmarked. And it's free."*

## Arquitetura: Palace

| Elemento | O que é | Escopo |
|----------|---------|--------|
| **Wings** | Projetos, pessoas ou tópicos | Ilimitado |
| **Rooms** | Subtópicos dentro de um wing | Auto-detectados |
| **Halls** | Tipos de memória (consistentes entre wings) | facts, events, discoveries, preferences, advice |
| **Closets** | Summaries apontando para conteúdo original | Buscáveis |
| **Drawers** | Arquivos verbatim originais | Nunca sumarizados |
| **Tunnels** | Conexões cross-wing para tópicos relacionados | Auto-criados |

## Storage Layers

| Layer | Conteúdo | Tamanho | Loading |
|-------|----------|---------|---------|
| **L0** | Identity (who is this AI?) | ~50 tokens | Sempre |
| **L1** | Facts críticos, team, preferences | ~120 tokens (AAAK) | Sempre |
| **L2** | Room recall, recent sessions | Sob demanda | Quando tópico aparece |
| **L3** | Deep semantic search | Sob demanda | Search explícito |

**Total wake-up:** ~170 tokens.

## Features Principais

### 1. Três modos de mining

| Modo | Input | Output |
|------|-------|--------|
| `projects` | Código, docs | Facts técnicos por room |
| `convos` | Exports Claude/ChatGPT/Slack | Eventos + discoveries |
| `general` | Qualquer texto | Auto-classifica em decisions, preferences, milestones |

### 2. Integrações

- **Claude Code native** via marketplace (`claude plugin install`)
- **MCP server** (Claude, ChatGPT, Cursor, Gemini) — 19 tools
- **Local models** via CLI + Python API
- **Gemini CLI** native support

### 3. Knowledge Graph

- Triples entity-relationship temporais
- SQLite local (sem Neo4j)
- Janelas de validade para facts (quando X virou verdade, quando deixou de ser)
- Queries históricas suportadas

### 4. Agentes Especialistas

- Wing + diário por agente
- Focus area com memória persistente
- Escala até 50+ agentes

### 5. Hooks Nativos Claude Code

| Hook | Trigger | Função |
|------|---------|--------|
| `save_hook` | A cada 15 mensagens | Força AI a salvar decisões/topics |
| `precompact_hook` | Antes de context compaction | Emergency save |

## Instalação

```bash
pip install mempalace
mempalace init ~/projects/myapp
mempalace mine ~/projects/myapp
```

### Plugin Claude Code

```bash
claude plugin marketplace add milla-jovovich/mempalace
claude plugin install --scope user mempalace
```

### MCP Server

```bash
claude mcp add mempalace -- python -m mempalace.mcp_server
```

## Tech Stack

- **Language:** Python 3.9+
- **Storage:** ChromaDB (semantic) + SQLite (graph)
- **Version:** 3.0.0
- **License:** MIT

## Benchmarks

| Métrica | Valor |
|---------|-------|
| R@5 em LongMemEval (raw mode) | 96.6% |
| R@5 com AAAK compression | 84.2% (regressão) |
| Improvement com wing+room filtering | +34% |
| Custo estimado anual | ~$0.70 vs ~$507 (summaries) |
| Tokens por wake-up | ~170 |

## Caveats (admitidos pelos autores em abril 2026)

1. **AAAK é lossy, não lossless** — contradição com as claims iniciais
2. **Headline 96.6% é raw mode**, não AAAK
3. **AAAK regride** no benchmark (84.2% vs 96.6%)
4. **Metadata filtering é ChromaDB padrão**, não novel moat
5. **O sistema continua útil**, mas as claims foram corrigidas

**Conclusão:** adotar raw mode. Ignorar AAAK.

## Fontes

- GitHub: https://github.com/milla-jovovich/mempalace
- README principal do repositório
- Hooks: `/hooks` do repo
- Update de transparência: abril 2026 (declarado no README)
