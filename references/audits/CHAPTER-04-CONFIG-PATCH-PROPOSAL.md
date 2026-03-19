# CHAPTER-04-CONFIG-PATCH-PROPOSAL.md

## Proposta de patch — camada avançada de memória

Arquivo alvo:
- `/root/.openclaw/openclaw.json`

## Objetivo
Aplicar a camada avançada do Módulo 4 para aproximar o OpenClaw da configuração ensinada no curso.

## Blocos a adicionar

```json
{
  "memorySearch": {
    "sources": ["memory", "sessions"],
    "query": {
      "hybrid": {
        "enabled": true,
        "vectorWeight": 0.5,
        "textWeight": 0.5
      }
    }
  },
  "contextPruning": {
    "mode": "cache-ttl",
    "ttl": "6h",
    "keepLastAssistants": 3
  },
  "compaction": {
    "mode": "default",
    "reserveTokensFloor": 30000,
    "memoryFlush": {
      "enabled": true,
      "softThresholdTokens": 40000,
      "prompt": "Before this context is compacted, extract and save all important information to memory files. Focus specifically on:\n1. DECISIONS made (what was decided and why)\n2. STATE CHANGES (what changed, what was configured, what was installed)\n3. LESSONS LEARNED (what worked, what didn't, insights)\n4. BLOCKERS or pending items waiting for input\n5. Key facts about projects, people, or systems discussed\nWrite to the appropriate memory files in /workspace/memory/ and /shared/ as needed. Do not skip — missing context is permanently lost after compaction."
    }
  }
}
```

## Impacto esperado

### memorySearch
- busca considera `memory` + `sessions`
- melhora recuperação de contexto salvo e de conversas antigas
- híbrido BM25 + vector melhora precisão para termos exatos + contexto semântico

### contextPruning
- aumenta retenção de contexto ativo
- reduz perda de fio em pausas maiores

### compaction / memoryFlush
- evita compactação cedo demais
- força extração mais disciplinada de memória antes da compactação

## Ponto de atenção
- Isso mexe no comportamento do motor do OpenClaw.
- O patch faz sentido frente ao curso, mas deve ser aplicado com cautela.
- Depois de editar, o ideal é validar se o serviço precisa de restart para assumir a nova config.

## Recomendação
O patch faz sentido e está alinhado com o curso.
A aplicação deve ocorrer só com sua validação explícita.
