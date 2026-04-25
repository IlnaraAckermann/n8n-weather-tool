# Bot de Clima no Telegram com N8N

[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker)](https://www.docker.com/)
[![N8N](https://img.shields.io/badge/N8N-Automation-E8305C?style=flat-square&logo=n8n)](https://n8n.io/)
[![Telegram](https://img.shields.io/badge/Telegram-Bot-0088cc?style=flat-square&logo=telegram)](https://telegram.org/)
[![OpenWeatherMap](https://img.shields.io/badge/OpenWeatherMap-Weather%20API-FF6B35?style=flat-square)](https://openweathermap.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg?style=flat-square)](https://github.com)

Este projeto entrega um chatbot de clima para Telegram usando N8N, com processamento em fila e IA para responder de forma criativa. A solução inclui:

- Recepção de mensagens via `Telegram Trigger`
- Processamento de fila com Redis + queue mode
- Consulta de clima via OpenWeatherMap
- Resposta por IA com personalidade customizável
- Possibilidade de adaptar para outros canais como WhatsApp, chat ou e-mail

## Arquivos principais

- `workflow-chatbot-telegram.json`: workflow principal exportado para importação no N8N
- `n8n-workflows/QueueProcess.json`: workflow de processamento em fila
- `n8n-workflows/Main WorkFlow - http request as tool.json`: variante usando `HTTP Request` para consultar OpenWeatherMap
- `n8n-workflows/Main WorkFlow - n8n native tool.json`: variante usando o node nativo `OpenWeatherMap`
- `docker-compose.yml` / `DockerCompose.yml`: orquestração dos containers Docker
- `docker-compose.md`: explicação da estrutura Docker
- `telegram-bot-setup.md`: guia de criação do bot Telegram

## Como executar

### Passo 1: Preparação

1. Copie `.env.example` para `.env`.
2. Preencha as variáveis internas (PostgreSQL, Redis, ngrok) e as chaves necessárias.
3. Execute:

```bash
docker-compose up -d
```

4. Abra o N8N em `http://localhost:5678`.

### Passo 2: Importar workflows

Escolha **uma das duas opções**:

#### Opção A: Fluxo completo (recomendado para iniciantes)

Importe apenas um arquivo:

- `workflow-chatbot-telegram.json`

Este arquivo contém todo o fluxo integrado: trigger do Telegram, processamento de mensagens, consulta de clima e envio de resposta.

#### Opção B: Fluxo dividido (recomendado para escalabilidade)

Importe dois arquivos em ordem:

1. `n8n-workflows/QueueProcess.json`
2. `n8n-workflows/Main WorkFlow - http request as tool.json` (ou a variante com o node nativo do OpenWeatherMap)

Esta abordagem separa a lógica de fila do processamento principal, permitindo melhor escalabilidade com múltiplos workers.

### Passo 3: Credenciais

Crie as credenciais **no N8N**:

- Telegram (com o token do BotFather)
- OpenWeatherMap (com a API key)
- OpenRouter (com a chave de API)

Depois, associe essas credenciais aos nodes correspondentes no workflow.

## Variáveis do Docker Compose

No `.env`, as variáveis necessárias são apenas para configurar o N8N e o túnel público:

- `WEBHOOK_URL` — endereço público do ngrok
- `NGROK_AUTHTOKEN` — token do ngrok
- Variáveis de banco de dados PostgreSQL e Redis (já preenchidas com valores padrão)

As credenciais do Telegram, OpenWeatherMap e OpenRouter **não devem ser adicionadas ao `.env`** — elas são configuradas diretamente na interface de credenciais do N8N.

## Diferenças entre os workflows

### `workflow-chatbot-telegram.json`

- **fluxo completo e independente**, pronto para importação.
- inclui trigger do Telegram, processamento de mensagens, consulta de clima e envio de resposta.
- não precisa importar o `QueueProcess.json`.
- recomendado para iniciantes e testes rápidos.

### `n8n-workflows/Main WorkFlow - http request as tool.json`

- usa o node `HTTP Request` para consultar o OpenWeatherMap.
- ideal quando você precisa de maior controle sobre headers, querystring e o formato da API.
- permite usar autenticação genérica e adaptar facilmente para outras APIs de clima.

### `n8n-workflows/Main WorkFlow - n8n native tool.json`

- usa o node nativo `OpenWeatherMap` do N8N.
- mais simples de configurar e mais integrado à plataforma.
- recomendado se você quer menos configuração manual.

### `n8n-workflows/QueueProcess.json`

- workflow de fila que agrupa e processa mensagens por usuário.
- usa Redis para enfileirar entradas e garantir que respostas não sejam conflitantes.
- implementa lógica de espera e de parsing das mensagens antes de enviar para o agente de IA.

## Personalização da personalidade do robô

A personalidade do bot está definida no node `AI Agent` via prompt. Basta alterar o texto do prompt e a `systemMessage` para mudar o comportamento.

Exemplos disponíveis em `n8n-workflows/agent-node-prompt-examples/`:

- `MESTRE YODA – Clima-tempo Yoda.json`
- `DEADPOOL.json`
- `LILO & STICH.json`
- `SMEAGOL.json`
- `Irmaos Wesley Harry Potter.json`

Você pode usar esses exemplos como base para criar personagens diferentes.

## Adaptação para outros cenários

O workflow pode ser adaptado para canais diferentes trocando apenas os nodes de entrada/saída:

- WhatsApp: substitua o `Telegram Trigger` e o node de envio por nodes do WhatsApp ou Twilio
- Chat web: use um webhook HTTP ou serviço de chat integrado
- E-mail: substitua por nodes de envio/recebimento de e-mail

A lógica de IA e a consulta de clima pode permanecer a mesma.

## Testes recomendados

- envie pelo menos 3 cidades diferentes
- teste uma cidade inexistente e verifique a resposta de erro amigável
- confira a formatação da mensagem, temperatura e alertas

## Exemplo de uso esperado

**Usuário:** "Como está o clima em Ribeirão Preto?"

**Bot:** resposta temática com temperatura, condição do tempo e um toque da personalidade escolhida.

Se a cidade não existir, o bot deve responder de maneira amigável e pedir para tentar outra cidade.

## Links úteis

- `docker-compose.md` — detalhes do Docker Compose
- `telegram-bot-setup.md` — passo a passo de criação do bot Telegram
- `n8n-workflows/agent-node-prompt-examples/` — exemplos de prompt para mudar a personalidade do robô
