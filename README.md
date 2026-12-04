# n8n-automations

Projeto pessoal para configurar e versionar automações usando n8n, com persistência em PostgreSQL e execução reproduzível via Docker Compose.

## Arquitetura

```
┌────────────┐      ┌──────────────┐
│    n8n     │─────▶│  PostgreSQL  │
│ :5678      │      │  (interno)   │
└─────┬──────┘      └──────┬───────┘
      │                    │
  volume n8n_data      volume postgres_data
```

- **n8n**: editor e executor dos workflows, exposto em `http://localhost:5678`.
- **PostgreSQL**: banco de dados do n8n (workflows, credenciais criptografadas, execuções). Não é exposto ao host.
- **Volumes nomeados**: `n8n_data` (configuração do n8n) e `postgres_data` (dados do banco). Os dados sobrevivem a `docker compose down` e a reinícios.
- Os serviços usam `restart: unless-stopped`.

## Pré-requisitos

- Docker Desktop (ou Docker Engine) com Docker Compose v2
- Git

## Como subir a stack

1. Clone o repositório e entre na pasta.
2. Crie o arquivo de ambiente a partir do modelo:
   ```powershell
   Copy-Item .env.example .env
   ```
3. Edite o `.env` e preencha:
   - `N8N_ENCRYPTION_KEY`: chave longa e aleatória. Guarde em um gerenciador de senhas e não troque depois de criar a instancia.
   - `POSTGRES_PASSWORD`: senha do banco.
4. Suba os serviços:
   ```powershell
   docker compose up -d
   ```
5. Acesse `http://localhost:5678` e crie a conta de administrador.

## Comandos úteis

| Ação | Comando |
|---|---|
| Ver estado | `docker compose ps -a` |
| Ver logs do n8n | `docker compose logs n8n --tail 50` |
| Parar mantendo os dados | `docker compose stop` |
| Remover containers mantendo os dados | `docker compose down` |
| Reiniciar | `docker compose restart` |

> Nunca use `docker compose down -v` se quiser manter seus dados: a opção `-v` apaga os volumes.

## Workflows versionados

Os workflows exportados ficam em `workflows/` (um JSON por workflow). Para exportar:

```powershell
docker compose exec -T n8n sh -c "rm -rf /tmp/export && mkdir -p /tmp/export && n8n export:workflow --all --separate --output=/tmp/export/"
docker compose cp n8n:/tmp/export/. workflows
```

Para importar em uma instância nova, use *Import from file* no menu do workflow, ou o comando `n8n import:workflow`.

Os exports não incluem credenciais, apenas referências por nome. As credenciais precisam ser recriadas em cada instância.

## Segurança

- O `.env` e qualquer arquivo com credenciais estão no `.gitignore`.
- Antes de commitar um export, procure por chaves (`sk-`, `apiKey`) nos JSONs.
- O n8n está configurado com `N8N_SECURE_COOKIE=false` para uso local por HTTP. Não exponha a porta 5678 diretamente na internet.

## Estrutura do repositório

```
.
├── docker-compose.yml
├── .env.example
├── .gitignore
├── README.md
└── workflows/
```
