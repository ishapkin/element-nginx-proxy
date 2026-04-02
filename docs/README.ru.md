# Element + Synapse Self-Hosted

Самохостинг мессенджера на базе протокола [Matrix](https://matrix.org/) с использованием [Synapse](https://github.com/element-hq/synapse) в качестве homeserver и [Element Web](https://github.com/element-hq/element-web) в качестве клиента.

## Стек

- **Synapse** — Matrix homeserver
- **Element Web** — веб-клиент
- **nginx-proxy** — обратный прокси с автоматическим SSL (Let's Encrypt)
- **Docker Compose** — оркестрация

## Быстрый старт

1. Создайте внешнюю сеть (если ещё не создана):
   ```bash
   docker network create nginx-proxy
   ```

2. Скопируйте файл переменных окружения и заполните своими значениями:
   ```bash
   cp .env.example .env
   ```

   Отредактируйте `.env`:
   ```env
   DOMAIN=yourdomain.com
   MATRIX_HOST=matrix.yourdomain.com
   ELEMENT_HOST=element.yourdomain.com
   LETSENCRYPT_EMAIL=you@yourdomain.com
   REGISTRATION_SHARED_SECRET=<случайная-строка>
   MACAROON_SECRET_KEY=<случайная-строка>
   FORM_SECRET=<случайная-строка>
   ```

   Сгенерировать секреты:
   ```bash
   openssl rand -hex 32
   ```

3. Запустите сервисы:
   ```bash
   docker compose up -d
   ```

4. Зарегистрируйте первого пользователя:
   ```bash
   docker exec -it synapse register_new_matrix_user -c /data/homeserver.yaml http://localhost:8008
   ```

## Структура проекта

```
├── docker-compose.yml          # Synapse + Element Web
├── .env.example                # Шаблон переменных окружения
├── config.json.template        # Шаблон конфигурации Element Web
├── homeserver.yaml.template    # Шаблон конфигурации Synapse
├── nginx.conf                  # Конфиг nginx для Element
└── synapse-data/
    ├── log.config              # Настройки логирования
    └── signing.key             # Ключ подписи сервера
```

## Требования

- Docker и Docker Compose
- Запущенный [nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) с [acme-companion](https://github.com/nginx-proxy/acme-companion) для SSL
- Домен с DNS-записями, указывающими на сервер
