# Docker Compose para N8N

Este arquivo explica a estrutura do `docker-compose.yml` usado para executar o N8N localmente com suporte a fila.

## Serviços principais

- `n8n-editor`
  - Executa o editor N8N.
  - Expõe a interface web em `http://localhost:5678`.
  - Usa o banco de dados PostgreSQL e Redis via rede Docker interna.

- `n8n-worker`
  - Executa o worker N8N para processar filas em segundo plano.
  - Ajuda a manter o editor leve e a processar as execuções em modo `queue`.

- `postgres`
  - Banco de dados relacional usado pelo N8N para armazenar workflows, credenciais e execuções.
  - Usa volume `postgres-data` para persistência.

- `redis`
  - Armazena a fila e o estado temporário usados pelo modo `queue` do N8N.
  - Usa volume `redis-data` para persistência.

- `ngrok`
  - Expõe o N8N local para a internet via túnel.
  - Útil para que o Telegram envie atualizações para o webhook.
  - Interface local em `http://localhost:4040`.

## Arquivo e nome do serviço

O projeto apresenta o arquivo `docker-compose.yml`.

## Rede e volumes

- Rede `n8n-network`: conecta todos os serviços internamente.
- Volumes persistentes:
  - `n8n-data`
  - `postgres-data`
  - `redis-data`
  - `ngrok-data`

## Variáveis de ambiente importantes

No `.env` você deve preencher as variáveis internas usadas pelo Docker Compose:

- `GENERIC_TIMEZONE`
- `TZ`
- `DB_TYPE`
- `DB_POSTGRESDB_DATABASE`
- `DB_POSTGRESDB_HOST`
- `DB_POSTGRESDB_PORT`
- `DB_POSTGRESDB_USER`
- `DB_POSTGRESDB_PASSWORD`
- `EXECUTIONS_MODE`
- `QUEUE_BULL_REDIS_HOST`
- `QUEUE_BULL_REDIS_PORT`
- `QUEUE_BULL_REDIS_PASSWORD`
- `REDIS_PASSWORD`
- `WEBHOOK_URL`
- `NGROK_AUTHTOKEN`

O webhook público é importante para que o Telegram consiga entregar mensagens ao N8N. Quando você usa ngrok, configure `WEBHOOK_URL` com o domínio público recebido pelo ngrok.

## Como iniciar

```bash
# Se usar o arquivo padrão docker-compose.yml
docker-compose up -d

```

## Observações

- O `n8n-editor` e o `n8n-worker` usam a mesma base de dados e fazem o processamento via `queue`.
- Se você quiser apenas rodar N8N sem fila, é possível ajustar `EXECUTIONS_MODE` para `regular` e remover o worker, mas o projeto foi feito para rodar em modo `queue`.
