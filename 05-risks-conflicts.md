# 05 — Riscos, Conflitos e O Que NÃO Adotar

## Riscos Técnicos

| Risco | Impacto | Mitigação |
|-------|---------|-----------|
| Python 3.9+ + ChromaDB no Windows podem ter quirks de instalação | Médio | Testar em venv isolado antes de adotar no AIOS core |
| SQLite lock em operações concorrentes entre workers | Alto (produção) | Usar em read-heavy scenarios; writes só em single-worker |
| `mempalace init` é destrutivo se rodado no diretório errado | Alto | Sempre testar em `./palace-test/` antes de `~/.mempalace` |
| Dependência externa nova (ChromaDB) adiciona supply chain risk | Médio | MIT + repo público mitigam; pinar versão específica |
| Performance de search semântico em base grande (>10k docs) | Médio | Benchmarks do projeto são em escala pequena; testar com carga real |
| Migration path se o projeto for abandonado | Médio | Raw text em ChromaDB é exportável; não há lock-in |

## Conflitos com Ferramentas Existentes

### Memory System AIOS (`C:/Users/.../memory/`)

**Conflito:** Duplicação potencial de memória curada.
**Solução:** Camadas complementares — MemPalace = captura automática via hooks; MEMORY.md = índice curado humano.

### mcpvault (já ativo)

**Conflito:** Ambos armazenam informação local.
**Solução:** mcpvault = filesystem-based pessoal (vault OneDrive/Fluux); MemPalace = semantic + graph. Complementares, não conflitam.

### Obsidian Integration (P1 planejado)

**Sobreposição:** MemPalace tem knowledge graph próprio via SQLite; Obsidian tem graph visual.
**Solução:** MemPalace substitui Obsidian para projetos onde search semântico importa mais que visualização (Materiais $100M Club, Influencers). Obsidian continua para casos onde o graph visual é o valor (brainstorming, spatial thinking).

### precompact Hook do AIOS (ESS-2.2 Done)

**Possível duplicação:** AIOS já tem `precompact` hook implementado como parte da story ESS-2.2.
**Ação necessária:** Verificar `D:/Projetos/MyAIOS/.claude/hooks/` antes de adotar o hook do MemPalace. Possivelmente adaptar o hook AIOS existente para chamar `mempalace save` em vez de reescrever.

### Save Hook a cada 15 mensagens

**Conflito:** AIOS não tem esse hook hoje.
**Solução:** adotar direto, sem conflito.

## O Que NÃO Adotar

| Feature | Por quê ignorar |
|---------|-----------------|
| **AAAK compression** | Lossy, regride benchmark de 96.6% → 84.2%. Autores admitiram em abril 2026. |
| **Headline marketing "96.6% recall"** | É raw mode apenas; AAAK é experimental e pior |
| **Claude plugin marketplace install sem sandbox** | Testar em venv isolado antes de instalar globalmente |
| **Mining de conversas antigas do Claude** | Overhead sem benefício claro no curto prazo |
| **Substituir `memory/MEMORY.md`** | Funciona, é curado, não quebra |
| **50+ agentes simultâneos** | Começar com 3-4 agentes (@dev, @qa, @architect), escalar conforme valor |

## O Que Pode Falhar

### Cenário 1: Install no Windows dá dor de cabeça
- **Probabilidade:** Média
- **Sintoma:** ChromaDB requer C++ build tools, versão específica de Python, etc.
- **Plano B:** Rodar em WSL (já temos WSL funcionando com CodeRabbit)

### Cenário 2: Benchmark real (com nossos dados) é pior que 96.6%
- **Probabilidade:** Alta — benchmark público é com dataset específico
- **Sintoma:** Recall <60% em queries reais do dia-a-dia
- **Plano B:** Usar apenas como camada de captura, não como search primary

### Cenário 3: MCP server tem 19 tools que bagunçam o catálogo AIOS
- **Probabilidade:** Média
- **Sintoma:** Claude fica confuso entre tools semelhantes
- **Plano B:** Gate as 19 tools via tool registry AIOS (`.aiox-core/data/tool-registry.yaml`)

### Cenário 4: Projeto abandonado / não mantido
- **Probabilidade:** Baixa-Média (repo ativo em abril 2026, mas single author)
- **Sintoma:** Sem commits por 6 meses
- **Plano B:** Fork + manutenção própria OU migração para alternativa

## Red Flags a Investigar Antes de Adotar

1. [ ] Verificar quantos contributors ativos o repo tem
2. [ ] Verificar se há issues abertas sem resposta há >30 dias
3. [ ] Testar install no Windows nativo (sem WSL) — se falhar, ajustar plano
4. [ ] Benchmark com 1 projeto real (Influencers) antes de expandir
5. [ ] Confirmar que raw text storage não viola ToS do Claude Code (dados locais, mas hook captura conversa)
6. [ ] Confirmar licenciamento comercial para uso no Corporate Multi-Agent OS (MIT — ok)
