# Docker: Nginx + PostgreSQL

Учебный пример: веб-сервер Nginx в контейнере Docker, запускаемый вместе с базой данных PostgreSQL через docker-compose.

## Структура проекта

- `Dockerfile` — сборка образа веб-сервера на базе `nginx:alpine`.
- `docker-compose.yml` — запуск веб-сервера и PostgreSQL.
- `config/default.conf` — конфигурация Nginx.
- `html/index.html` — статическая страница, отдаваемая Nginx.
- `pgdata/` — данные базы Postgres на хост-машине (создаётся автоматически).

## Dockerfile

```dockerfile
FROM nginx:alpine

COPY config/default.conf /etc/nginx/conf.d/default.conf
COPY html/ /usr/share/nginx/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

## docker-compose.yml

```yaml
services:
  db:
    image: postgres:16
    container_name: demo_postgres
    environment:
      POSTGRES_USER: demo_user
      POSTGRES_PASSWORD: demo_password
      POSTGRES_DB: demo_user
    ports:
      - "5432:5432"
    volumes:
      - ./pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U demo_user || exit 1"]
      interval: 5s
      timeout: 5s
      retries: 5

  web:
    build: .
    container_name: demo_web
    ports:
      - "8080:80"
    depends_on:
      db:
        condition: service_healthy
```

## Запуск

1. Собрать и запустить контейнеры:

   ```bash
   docker compose up --build
   ```

2. Открыть веб-страницу:

   ```text
   http://localhost:8080
   ```

3. Остановить контейнеры:

   ```bash
   Ctrl + C
   ```

Данные базы сохраняются в каталоге `pgdata` на хосте, поэтому при повторном запуске БД не инициализируется заново.
