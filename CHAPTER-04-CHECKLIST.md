# CHAPTER-04-CHECKLIST.md

## Checklist oficial consolidado — Módulo 4: Sistema de Memória

## Bloco 1 — Fundamentos da memória
- [x] Explicar o problema do esquecimento entre sessões
- [x] Explicar a solução em memória por camadas
- [x] Explicar a diferença entre memória ativa, memória persistida e busca
- [x] Explicar o que é carregado sempre
- [x] Explicar o que é buscado sob demanda
- [x] Explicar a diferença entre a aula de fundação e a aula nova de atualização

## Bloco 2 — Arquitetura de arquivos
- [x] Criar `memory/context/`
- [x] Criar `memory/projects/`
- [x] Criar `memory/sessions/`
- [x] Criar `memory/integrations/`
- [x] Criar `memory/feedback/`
- [x] Criar `memory/context/decisions.md`
- [x] Criar `memory/context/lessons.md`
- [x] Criar `memory/context/people.md`
- [x] Criar `memory/context/business-context.md`
- [x] Criar `memory/pending.md`
- [x] Criar pelo menos um projeto em `memory/projects/`
- [x] Criar `memory/sessions/YYYY-MM-DD.md`
- [x] Criar `MEMORY.md` como índice
- [x] Marcar explicitamente o legado anterior
- [x] Garantir que `MEMORY.md` não duplique conteúdo detalhado

## Bloco 3 — Regras de gravação e organização
- [x] Atualizar `AGENTS.md` com a nova arquitetura
- [x] Definir onde salvar decisions / lessons / people / projects / pending / sessions
- [x] Mostrar exemplos práticos de salvamento correto
- [x] Mostrar exemplo prático de uma decisão virando memória permanente
- [x] Definir política de retenção das lições táticas
- [x] Definir política de consolidação periódica de sessões para contexto curado

## Bloco 4 — Compactação e preservação de contexto
- [x] Registrar no `AGENTS.md` a regra inviolável de extração antes de compactar
- [x] Criar checklist explícito e reutilizável de compactação
- [x] Garantir que o checklist inclua: decisions, lessons, people, projects, pending
- [x] Auditar a configuração atual de `compaction`
- [x] Auditar `memoryFlush.enabled`
- [x] Auditar `softThresholdTokens`
- [x] Auditar `reserveTokensFloor`
- [x] Auditar o prompt customizado de flush
- [x] Decidir se a configuração recomendada do curso será aplicada agora

## Bloco 5 — Busca e recuperação
- [x] Registrar uso de `memory_search`
- [x] Registrar uso de `memory_get`
- [x] Explicar com clareza quando usar `memory_search`
- [x] Explicar com clareza quando usar `memory_get`
- [x] Auditar se a busca deve consultar `memory` + `sessions`
- [x] Auditar se a busca híbrida BM25 + vector deve entrar agora

## Bloco 6 — Feedback loops
- [x] Criar `memory/feedback/content.json`
- [x] Criar `memory/feedback/tasks.json`
- [x] Criar `memory/feedback/tone.json`
- [x] Definir regra explícita de consulta ao feedback antes de repetir sugestão rejeitada
- [x] Definir exemplo prático de approve/reject virando memória operacional

## Bloco 7 — Atualização do motor do OpenClaw
- [x] Auditar config real em `/root/.openclaw/openclaw.json`
- [x] Verificar `memorySearch.sources`
- [x] Verificar busca híbrida
- [x] Verificar `contextPruning.mode`
- [x] Verificar `contextPruning.ttl`
- [x] Verificar `keepLastAssistants`
- [x] Verificar `compaction.memoryFlush`
- [x] Montar patch seguro, se necessário
- [x] Aplicar patch, se aprovado e seguro
- [x] Adaptar patch ao schema real desta versão do OpenClaw
- [x] Validar config com `openclaw status`

## Bloco 8 — Validação final e encerramento 100%
- [x] Validar consistência entre `MEMORY.md`, `AGENTS.md` e pastas da memória
- [x] Validar consistência entre arquitetura base e aula 2
- [x] Validar que compactação ficou coberta de forma explícita
- [x] Validar que o módulo reflete fundação + atualização
- [x] Registrar status final do capítulo
- [ ] Declarar o módulo encerrado com 100%

---

## Leitura objetiva do estado atual

### Feito
- Estrutura base da memória
- Índice `MEMORY.md`
- Arquivos-base de contexto
- Sessão diária no novo padrão
- Regras no `AGENTS.md`
- Feedback loops criados
- Compactação documentada e reforçada
- Camada avançada aplicada e validada no schema real do OpenClaw

### Ponto de atenção
- Busca semântica ainda não está operacional porque não há provider de embeddings configurado
- `openclaw memory status --deep` mostra `Indexed: 0/13 files · 0 chunks` e `Provider: none`

### Falta para 100%
- Configurar provider de embeddings para semantic recall real
- Validar indexação da memória com chunks reais
- Só então declarar o módulo encerrado com 100%
