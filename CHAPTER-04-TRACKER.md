# CHAPTER-04-TRACKER.md

## Capítulo atual
- **Curso:** Sistema de Memória
- **Capítulo:** Módulo 4
- **Status geral:** Em implementação

## Materiais recebidos
- PRD: arquitetura de memória
- Prompt do Módulo 4
- Template de `MEMORY.md`
- Templates de `decisions.md`, `lessons.md`, `pending.md`, `people.md`, `projects.md`
- Documento complementar: evolução da memória / fase 4 / melhorias de engine

## Escopo do capítulo

### Bloco A — Arquitetura de memória
- Estrutura de pastas
- Arquivos-base de contexto
- `MEMORY.md` como índice
- `sessions/`, `projects/`, `integrations/`, `feedback/`, `pending`

### Bloco B — Regras operacionais
- Atualizar `AGENTS.md`
- Regra inviolável: antes de compactar, extrair lições, decisões, people, projects e pending
- Explicação de carregado vs buscado
- Explicação de como salvar corretamente

### Bloco C — Camada avançada / engine
- Busca híbrida BM25 + vector
- `sources: ["memory", "sessions"]`
- `contextPruning` com TTL maior
- `memoryFlush` com threshold maior e prompt customizado
- **Status:** avaliar depois da arquitetura base

## Estado atual
- Arquitetura base: **IMPLEMENTADA NA BASE**
- Regras operacionais: **IMPLEMENTADAS NA BASE**
- Migração da memória atual: **IMPLEMENTADA NA BASE**
- Engine/config do OpenClaw: **NÃO INICIADO**

## Próximas etapas
1. Validar arquivos finais e consistência
2. Decidir se a camada avançada entra agora ou depois
3. Dar status final do capítulo
