# 📒 guestbook — стартовый репозиторий воркшопа

Небольшая **гостевая книга** на FastAPI: можно оставить сообщение и посмотреть все оставленные. Данные хранятся в PostgreSQL.

## Что умеет

- `GET /` — приветствие
- `GET /health` — проверка «жив ли сервис»
- `GET /messages` — список сообщений (новые сверху)
- `POST /messages` — добавить сообщение: тело `{"author": "...", "text": "..."}`

## Запуск

```bash
cp .env.example .env      # задайте свой POSTGRES_PASSWORD
docker compose up --build
```

Приложение: http://localhost:8000 (порт БД наружу не проброшен). Данные хранятся в volume `pgdata` и переживают `docker compose down` / `up`.

Локально без Docker: `uv sync && uv run uvicorn main:app` (нужен PostgreSQL, параметры — в `.env`).

Зависимости: `uv add <пакет>`, версия Python — в `.python-version`.

