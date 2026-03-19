# Arquitetura de Memória

## Estrutura
- `memory/context/` → contexto permanente e curado
- `memory/projects/` → um arquivo por projeto
- `memory/sessions/` → diário de sessões relevantes
- `memory/integrations/` → mapa de integrações
- `memory/feedback/` → loops de approve/reject
- `memory/pending.md` → aguardando input

## Regra geral
Sessão relevante vira registro em `memory/sessions/YYYY-MM-DD.md`.
O que for permanente ou curado deve ser consolidado nos arquivos de contexto, projetos ou pendências.

## Retenção
- Lições estratégicas permanecem
- Lições táticas expiram em 30 dias
- Sessões servem como captura do dia e depois devem alimentar contexto curado quando fizer sentido

## Exemplos
Exemplos de uso e salvamento vivem em `memory/MEMORY-USAGE-EXAMPLES.md`.
