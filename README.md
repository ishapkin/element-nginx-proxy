# Element + Synapse Self-Hosted

[Русская версия](docs/README.ru.md)

Self-hosted messenger based on the [Matrix](https://matrix.org/) protocol, using [Synapse](https://github.com/element-hq/synapse) as the homeserver and [Element Web](https://github.com/element-hq/element-web) as the client.

## Stack

- **Synapse** — Matrix homeserver
- **Element Web** — web client
- **nginx-proxy** — reverse proxy with automatic SSL (Let's Encrypt)
- **Docker Compose** — orchestration

## Quick Start

1. Create an external network (if not already created):
   ```bash
   docker network create nginx-proxy
   ```

2. Copy the environment file and fill in your values:
   ```bash
   cp .env.example .env
   ```

   Edit `.env`:
   ```env
   DOMAIN=yourdomain.com
   MATRIX_HOST=matrix.yourdomain.com
   ELEMENT_HOST=element.yourdomain.com
   LETSENCRYPT_EMAIL=you@yourdomain.com
   REGISTRATION_SHARED_SECRET=<generate-a-random-string>
   MACAROON_SECRET_KEY=<generate-a-random-string>
   FORM_SECRET=<generate-a-random-string>
   ```

   Generate secrets with:
   ```bash
   openssl rand -hex 32
   ```

3. Start the services:
   ```bash
   docker compose up -d
   ```

4. Register the first user:
   ```bash
   docker exec -it synapse register_new_matrix_user -c /data/homeserver.yaml http://localhost:8008
   ```

## Structure

```
├── docker-compose.yml          # Synapse + Element Web
├── .env.example                # Environment variables template
├── config.json.template        # Element Web configuration template
├── homeserver.yaml.template    # Synapse configuration template
├── nginx.conf                  # nginx config for Element
└── synapse-data/
    ├── log.config              # Logging settings
    └── signing.key             # Server signing key
```

## Requirements

- Docker and Docker Compose
- Running [nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) with [acme-companion](https://github.com/nginx-proxy/acme-companion) for SSL
- Domain with DNS records pointing to the server
