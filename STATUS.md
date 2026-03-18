# STATUS.md

_Atualizado em 2026-03-18 21:55 UTC_

## Panorama geral

- Instalação OpenClaw ativa no host `srv1294597`
- Gateway local ativo via systemd
- Modelo padrão configurado: `openai-codex/gpt-5.4`
- Workspace principal: `/root/.openclaw/workspace`
- Sessão principal funcionando via Telegram

## APIs / integrações conectadas

### 1) OpenAI Codex
- Provider autenticado: `openai-codex`
- Modo de autenticação: `oauth`
- Modelo principal configurado: `openai-codex/gpt-5.4`

### 2) Telegram
- Plugin Telegram habilitado
- Canal Telegram ativo e saudável (`OK`)
- Política de DM: allowlist
- Conta detectada: `1/1`

## Serviços

- Gateway service: instalado, habilitado e rodando
- Node service: não instalado
- Tailscale: desligado
- Gateway: local em loopback (`ws://127.0.0.1:18789`)

## Segurança / observações

### Status geral
- Críticos: 0
- Avisos: 2
- Informativos: 1

### Avisos atuais
1. **Trusted proxies não configurados**
   - Hoje isso não é grave se o painel continuar local-only.
   - Passa a importar se você expuser a UI por reverse proxy.

2. **Algumas regras `gateway.nodes.denyCommands` são ineficazes**
   - A configuração atual usa nomes que não correspondem exatamente ao que o OpenClaw espera.
   - Vale revisar depois para endurecer a política corretamente.

## O que já foi feito até agora

- OpenClaw onboard executado hoje
- Workspace inicial criado
- Telegram conectado
- Preferência registrada: responder sempre em pt-BR
- Memória diária iniciada em `memory/2026-03-18.md`

## Memória / histórico

- `MEMORY.md`: ainda não existe
- Arquivos diários de memória: 1
- Jobs cron: 0

## Arquivos principais no workspace

- `AGENTS.md`
- `SOUL.md`
- `USER.md`
- `IDENTITY.md`
- `TOOLS.md`
- `HEARTBEAT.md`
- `BOOTSTRAP.md`
- `STATUS.md`
- `memory/2026-03-18.md`

## O que parece OK agora

- OpenClaw está rodando
- Telegram está conectado
- Modelo padrão está definido
- Sessão ativa está funcional
- Heartbeat está configurado para 30 min
- Não há erros críticos no audit

## O que ainda falta organizar

- Definir identidade do assistente em `IDENTITY.md`
- Preencher `USER.md` com mais contexto seu
- Criar `MEMORY.md` para memória de longo prazo
- Remover `BOOTSTRAP.md` quando terminarmos a configuração inicial
- Revisar e corrigir warnings de segurança

## Próximos passos recomendados

1. Definir meu nome / vibe / emoji
2. Montar um `MEMORY.md` inicial
3. Criar um painel mais completo com:
   - serviços
   - canais conectados
   - preferências suas
   - cron jobs
   - saúde geral
4. Revisar segurança do gateway
