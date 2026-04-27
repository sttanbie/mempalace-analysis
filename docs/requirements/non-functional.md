# Non-Functional Requirements — MemPalace Integration

**Versão:** 1.0 | **Data:** 2026-04-17

---

## Performance (NFR-PER)

| ID | Requisito | Métrica | Condição |
|----|-----------|---------|----------|
| NFR-PER-001 | Busca semântica responde em tempo aceitável para uso interativo | `mempalace search` retorna resultados em <10s para palace com ≤5.000 drawers | CPU sem GPU, Windows nativo |
| NFR-PER-002 | Hooks Stop e PreCompact não adicionam latência perceptível ao fluxo normal | Hook retorna em <500ms quando não é momento de save (maioria das execuções) | Conforme design principle do upstream |
| NFR-PER-003 | Mining de projeto pequeno (≤50 arquivos, ≤10MB total) conclui sem interrupção manual | `mempalace mine` completa em <60 min para 50 arquivos em CPU sem GPU | Windows nativo, Python 3.9+ |

---

## Privacidade (NFR-PRV)

| ID | Requisito | Verificação |
|----|-----------|-------------|
| NFR-PRV-001 | Nenhum dado de conversa, código ou documento sai da máquina local durante operações de mining, search ou wake-up | Monitorar tráfego de rede durante operação; zero requests externos para operações core |
| NFR-PRV-002 | Palace não contém credenciais, tokens ou secrets que existam nos projetos minerados | `mempalace.yaml` e `.gitignore` protegem arquivos MemPalace; arquivos `.env` e `secrets.*` estão em SKIP list do miner |

---

## Compatibilidade (NFR-CPT)

| ID | Requisito | Verificação |
|----|-----------|-------------|
| NFR-CPT-001 | MemPalace instala e opera em Windows nativo (Git Bash) sem C++ build tools adicionais usando wheels pré-compiladas | `pip install mempalace` conclui sem erros em Windows nativo (validado no POC com 3.0.0) |
| NFR-CPT-002 | Operações com conteúdo UTF-8 (PT-BR, caracteres especiais) funcionam com workaround de encoding documentado até fix upstream | Comandos com `PYTHONIOENCODING=utf-8 PYTHONUTF8=1` não geram UnicodeEncodeError (cp1252) no console Windows |

---

## Manutenibilidade (NFR-MNT)

| ID | Requisito | Verificação |
|----|-----------|-------------|
| NFR-MNT-001 | Abstraction layer `memory_layer.*` isola dependência do MemPalace; substituição por Letta documentada com migration path de ≤24h de esforço | MPL-2.6 produz `memory_layer.*` com migration guide; code review confirma zero vazamentos de `mempalace.*` para fora da camada |
| NFR-MNT-002 | Palace é recuperável após falha; re-mine incremental não destrói dados existentes | `mempalace repair` documentado; re-run de mine em palace existente não reduz contagem de drawers |
