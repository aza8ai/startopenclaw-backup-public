# CHAPTER-04-CHECKLIST.md

## Checklist oficial consolidado — Módulo 4: Sistema de Memória

## Bloco 1 — Fundamentos da memória
- [ ] Explicar o problema do esquecimento entre sessões
- [ ] Explicar a solução em memória por camadas
- [ ] Explicar a diferença entre memória ativa, memória persistida e busca
- [ ] Explicar o que é carregado sempre
- [ ] Explicar o que é buscado sob demanda
- [ ] Explicar a diferença entre a aula de fundação e a aula nova de atualização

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
- [ ] Aposentar ou marcar explicitamente o legado anterior
- [ ] Garantir que `MEMORY.md` não duplique conteúdo detalhado

## Bloco 3 — Regras de gravação e organização
- [x] Atualizar `AGENTS.md` com a nova arquitetura
- [x] Definir onde salvar decisions / lessons / people / projects / pending / sessions
- [ ] Mostrar exemplos práticos de salvamento correto
- [ ] Mostrar exemplo prático de uma decisão virando memória permanente
- [ ] Definir política de retenção das lições táticas
- [ ] Definir política de consolidação periódica de sessões para contexto curado

## Bloco 4 — Compactação e preservação de contexto
- [x] Registrar no `AGENTS.md` a regra inviolável de extração antes de compactar
- [ ] Criar checklist explícito e reutilizável de compactação
- [ ] Garantir que o checklist inclua: decisions, lessons, people, projects, pending
- [ ] Auditar a configuração atual de `compaction`
- [ ] Auditar `memoryFlush.enabled`
- [ ] Auditar `softThresholdTokens`
- [ ] Auditar `reserveTokensFloor`
- [ ] Auditar o prompt customizado de flush
- [ ] Decidir se a configuração recomendada do curso será aplicada agora

## Bloco 5 — Busca e recuperação
- [x] Registrar uso de `memory_search`
- [x] Registrar uso de `memory_get`
- [x] Explicar com clareza quando usar `memory_search`
- [x] Explicar com clareza quando usar `memory_get`
- [ ] Auditar se a busca deve consultar `memory` + `sessions`
- [ ] Auditar se a busca híbrida BM25 + vector deve entrar agora

## Bloco 6 — Feedback loops
- [x] Criar `memory/feedback/content.json`
- [x] Criar `memory/feedback/tasks.json`
- [x] Criar `memory/feedback/tone.json`
- [ ] Definir regra explícita de consulta ao feedback antes de repetir sugestão rejeitada
- [ ] Definir exemplo prático de approve/reject virando memória operacional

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

## Bloco 8 — Validação final e encerramento 100%
- [ ] Validar consistência entre `MEMORY.md`, `AGENTS.md` e pastas da memória
- [ ] Validar consistência entre arquitetura base e aula 2
- [ ] Validar que compactação ficou coberta de forma explícita
- [ ] Validar que o módulo reflete fundação + atualização
- [ ] Registrar status final do capítulo
- [ ] Declarar o módulo encerrado com 100%

---

## Leitura objetiva do estado atual

### Já feito
- Estrutura base da memória
- Índice `MEMORY.md`
- Arquivos-base de contexto
- Sessão diária no novo padrão
- Regras iniciais no `AGENTS.md`
- Feedback loops criados

### Parcial
- Legado pré-migração ainda precisa de status mais explícito no índice
- `openclaw status` mostra `Memory: 0 files · 0 chunks`, então a indexação/recall ainda precisa ser observada no uso real

### Não iniciado
- Fechamento formal de 100%
fechamento da camada avançada

### Não iniciado
- Auditoria profunda da config do OpenClaw
- Decisão final sobre aplicar a configuração avançada
- Fechamento formal de 100%
100%
onfig do OpenClaw
- Decisão final sobre aplicar a configuração avançada
- Fechamento formal de 100%
