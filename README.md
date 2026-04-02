# Element + Synapse Self-Hosted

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

2. Edit `docker-compose.yml` — replace `example.com` with your domain.

3. Edit `config.json` — set your homeserver address.

4. Start the services:
   ```bash
   docker compose up -d
   ```

5. Register the first user:
   ```bash
   docker exec -it synapse register_new_matrix_user -c /data/homeserver.yaml http://localhost:8008
   ```

## Structure

```
├── docker-compose.yml       # Synapse + Element Web
├── config.json              # Element Web configuration
├── nginx.conf               # nginx config for Element
└── synapse-data/
    ├── homeserver.yaml      # Synapse configuration
    ├── log.config           # Logging settings
    └── signing.key          # Server signing key
```

## Requirements

- Docker and Docker Compose
- Running [nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) with [acme-companion](https://github.com/nginx-proxy/acme-companion) for SSL
- Domain with DNS records pointing to the server
