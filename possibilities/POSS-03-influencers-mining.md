# POSS-03 — Mining Knowledge Base Influencers AI Tech

## O que é

POC de mining dos 8 intelligence.md existentes em `D:/Projetos/03 Sandbox/influencers-ai-tech/` (pasta legada) usando MemPalace, criando uma wing dedicada que torne o conteúdo pesquisável semanticamente.

**Este é o POC P0 — primeiro projeto a executar.**

## Por que faz sentido

| Por quê | Detalhes |
|---------|----------|
| **Menor risco do ecossistema** | Não é production, sem usuários, sem SLA |
| **Maior fit conceitual** | O projeto **é** um knowledge base; MemPalace **é** infraestrutura de KB |
| **Validação de tudo** | Se funcionar aqui, justifica adoção em outros projetos |
| **Esforço mínimo** | 1 dia de trabalho total |
| **Mapeado em cross-project** | Já estava como P0 no `cross-project-opportunities-2026-04-06.md` |

## Como funcionaria

```bash
# Setup
cd ~/sandbox-mempalace
python -m venv venv
source venv/Scripts/activate
pip install mempalace

# Init
mempalace init ./palace-influencers
cd ./palace-influencers

# Mine
mempalace mine "D:/Projetos/03 Sandbox/influencers-ai-tech/" --mode general

# Validate
mempalace search "karpathy knowledge base pattern"
mempalace search "metaclaw skill extraction"
mempalace search "artem retrospective second brain"
```

## Acceptance criteria (rascunho)

- [ ] AC1: Venv isolado criado em `~/sandbox-mempalace/venv`
- [ ] AC2: `pip install mempalace` completa sem erros no Windows
- [ ] AC3: `mempalace init` cria estrutura ChromaDB + SQLite
- [ ] AC4: `mempalace mine` processa todos os 8 intelligence.md sem erro
- [ ] AC5: Query "karpathy knowledge base pattern" retorna o intelligence.md correto na top-3
- [ ] AC6: Query "addyosmani code review" retorna conteúdo relevante
- [ ] AC7: Wing "influencers-ai-tech" criada automaticamente
- [ ] AC8: Knowledge graph SQLite tem pelo menos 20 entities extraídas
- [ ] AC9: Documentação em `mempalace-analysis/poc-results.md` com queries testadas e resultados
- [ ] AC10: Decisão GO/NO-GO documentada para prosseguir com POSS-01

## Esforço

S — 1 dia (incluindo install, mining, 10+ queries de teste, documentação)

## Dependências

- Pasta `D:/Projetos/03 Sandbox/influencers-ai-tech/` acessível
- Python 3.9+ no Windows (provavelmente já tem)
- Conexão internet para pip install

## Riscos específicos

| Risco | Mitigação |
|-------|-----------|
| ChromaDB requer C++ build tools | Plano B: tentar em WSL |
| Mining não captura estrutura dos intelligence.md | Inspecionar output; ajustar modo (general vs projects) |
| Recall < 80% em queries reais | Documentar como fail; tentar tunning de wings/rooms |
| Demora >1 dia | Cap em 1 dia; se exceder, é fail e re-avaliar |

## Critério de sucesso (decisão GO/NO-GO)

**GO** se:
- Install funcionou sem hacks
- 8/10 queries de teste retornaram conteúdo relevante na top-3
- Tempo total < 1 dia

**NO-GO** se:
- Install precisou de >2 workarounds
- Recall <60%
- Tempo >2 dias

## Decisão

**Recomendação:** EXECUTAR ESTA SEMANA. É o gate de validação para todas as outras possibilidades.

**Sequência:** POSS-03 → (se GO) → POSS-01 → POSS-02 → ...
