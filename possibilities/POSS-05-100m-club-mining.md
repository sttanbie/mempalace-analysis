# POSS-05 — Mining Batch Materiais $100M Club

## O que é

Mining dos 12 PDFs (Hormozi, frameworks, playbooks) em `Materiais $100M Club` usando MemPalace, transformando uma reference library passiva em knowledge base pesquisável.

## Por que faz sentido

Mapeado como P1 em `cross-project-opportunities-2026-04-06.md`:
> "12 PDFs sem index, sem backlinks — Karpathy KB pattern compilaria em wiki .md pesquisável"

Hoje:
- 12 PDFs, sem index
- Para encontrar um framework específico, é leitura linear
- Não há cross-reference entre conceitos

Com MemPalace:
- Query: "como Hormozi recomenda definir oferta?"
- Retorna trecho exato do PDF correto
- Tunnels conectam conceitos similares entre PDFs

## Como funcionaria

```bash
mempalace mine "D:/Materiais $100M Club/" --mode general

# Resultado
# Wing: 100m_club
# Rooms: oferta, traffic, pricing, scaling, mindset
# Halls: facts (frameworks), advice (recomendações), discoveries (insights)
# Drawers: PDFs originais como reference
```

## Acceptance criteria (rascunho)

- [ ] AC1: 12 PDFs minerados sem erro
- [ ] AC2: Wing `100m_club` criada com 5+ rooms
- [ ] AC3: Pelo menos 50 facts/advice extraídos
- [ ] AC4: Query "como definir grand slam offer" retorna trecho correto
- [ ] AC5: Query "scaling traffic strategy" retorna 3+ resultados ranqueados
- [ ] AC6: Tunnels entre rooms (ex: oferta ↔ pricing)
- [ ] AC7: PDFs originais permanecem inalterados (read-only)
- [ ] AC8: Dump da wing exportável como markdown para Obsidian (opcional)

## Esforço

S — 4h (mining batch + validação de queries)

## Dependências

- POSS-03 validado
- PDFs em `D:/Materiais $100M Club/` acessíveis (verificar path real)
- MemPalace suporta PDFs como input (verificar; senão, converter para .md primeiro)

## Riscos específicos

| Risco | Mitigação |
|-------|-----------|
| MemPalace não suporta PDFs nativamente | Pre-process: pdf → markdown via skill `pdf` |
| OCR ruim em PDFs scaneados | Verificar; se algum for scan, usar OCR antes |
| Conteúdo licenciado — não distribuir | Local-only, sem export público |

## Decisão

**Recomendação:** P1 — quick win após POSS-03.

**Valor:** transformar referência passiva em ferramenta ativa de consulta diária.
