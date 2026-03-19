# 1PASSWORD-ROOT-ACCESS.md

## Objetivo
Documentar como o acesso ao 1Password foi estruturado neste host para a operação do OpenClaw sem hardcode de segredos no workspace.

## Leitura correta do setup

O acesso ao 1Password neste ambiente foi desenhado para funcionar via **Service Account** no contexto do **root / serviço**, e não por cópia manual de segredos para arquivos `.md`, `.env` de projeto ou hardcode em código.

## O que foi confirmado

### 1. Existe um Service Account no vault `OpenClaw`
Itens vistos no vault `OpenClaw`:
- `op-service-account-token`
- `telegram-bot-token`
- `openrouter-api-key`
- `github-token`
- `openai-api-key`

### 2. O root já possui `OP_SERVICE_ACCOUNT_TOKEN` no ambiente
Isso confirma que o acesso ao 1Password foi preparado no nível do ambiente/root, permitindo chamadas do `op` sem expor credenciais diretamente no workspace.

### 3. O objetivo de segurança faz sentido
A estratégia foi:
- evitar hardcode de segredos
- evitar espalhar chaves em arquivos do workspace
- centralizar acesso via 1Password
- manter o segredo sensível no contexto do root/serviço

## Conclusão operacional

O fluxo correto não é salvar APIs diretamente nos arquivos da memória.
O fluxo correto é:
1. manter o segredo no 1Password
2. permitir acesso seguro via Service Account
3. usar root/serviço para resolver os segredos quando necessário

## O que isso implica para o futuro

Quando precisarmos usar um segredo novo (ex.: embeddings):
- primeiro verificar se o item já existe no vault `OpenClaw`
- depois verificar como o ambiente/root expõe ou consome esse segredo
- só então configurar o serviço

## Ponto de atenção

Ainda existe uma limitação operacional neste ambiente para o uso ideal do skill de 1Password via `tmux`, mas isso não invalida a arquitetura de segurança adotada. A arquitetura base está correta: **Service Account + root + sem hardcode**.
