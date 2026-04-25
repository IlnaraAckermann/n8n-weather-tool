# Criação do Bot no Telegram

Este documento explica como criar o bot no Telegram e como configurar as credenciais necessárias no N8N.

## 1. Criar o bot com o BotFather

1. Abra o Telegram e converse com o usuário `@BotFather`.
2. Envie `/newbot`.
3. Escolha um nome para o bot.
4. Escolha um username único que termine em `bot`.
5. Copie o token retornado pelo BotFather.

Exemplo de token:

```text
123456789:ABCDefGHIjklMNOpQrSTUvwxYZ
```

Este token será o `TELEGRAM_BOT_TOKEN`.

## 2. Configurar o webhook

O bot precisa receber mensagens em um endpoint público. Existem duas opções:

- usar o `ngrok` integrado no Docker Compose
- usar um domínio/servidor público próprio

### Usando ngrok

1. Inicie os containers com `docker-compose up -d`.
2. Acesse `http://localhost:4040` para ver o domínio público gerado.
3. Copie o endereço público e configure `WEBHOOK_URL` no `.env`.

Por exemplo:

```env
WEBHOOK_URL=https://seu-subdominio.ngrok-free.dev
```

4. No N8N, configure o webhook do node Telegram Trigger para usar este endereço público.

## 3. Configurar credenciais no N8N

Após abrir o N8N em `http://localhost:5678`:

1. Acesse `Credentials`.
2. Crie uma credencial do tipo `Telegram API` ou `Telegram Bot`.
3. Cole o token do BotFather.
4. Crie uma credencial do tipo `OpenWeatherMap`.
5. Cole a chave da API do OpenWeatherMap.
6. Crie uma credencial do tipo `OpenRouter` (se o workflow usar OpenRouter para IA).
7. Cole a chave `OPENROUTER_API_KEY`.

## 4. Importar os workflows

Escolha **uma das duas opções** abaixo:

### Opção A: Fluxo Completo (mais simples)

Importe apenas um arquivo:

- `workflow-chatbot-telegram.json`

Este arquivo contém todo o fluxo integrado sem dependências externas.

### Opção B: Fluxo Dividido (melhor para escalabilidade)

Importe dois arquivos **em ordem**:

1. Primeiro: `n8n-workflows/QueueProcess.json`
2. Depois: `n8n-workflows/Main WorkFlow - http request as tool.json` (ou `Main WorkFlow - n8n native tool.json`)

## 5. Testar o bot

Envie mensagens de teste para o bot no Telegram:

- `Como está o clima em Ribeirão Preto?`
- `Qual a previsão para São Paulo?`
- `Vai chover em Curitiba hoje?`

### Erros esperados

- se a cidade não existe, o bot deve apresentar uma resposta amigável e pedir para informar outra cidade
- se o serviço de clima não responder, a resposta deve ser simpática e indicar que o bot não conseguiu obter os dados no momento

## 6. Observação sobre variáveis

As variáveis principais esperadas para o bot são:

- `OPENWEATHER_API_KEY`
- `TELEGRAM_BOT_TOKEN`
- `OPENROUTER_API_KEY`

Essas variáveis podem ser usadas como placeholders ou referências quando você criar credenciais dentro do N8N.
