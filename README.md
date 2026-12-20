# pz7-redis

Учебный проект: кэш на Redis с TTL.

## Запуск Redis

docker run --name redis -p 6379:6379 -d redis

## Запуск сервера

go run ./cmd/server

## Маршруты

- `GET /set?key=...&value=...` — сохранить с TTL 10s
- `GET /get?key=...` — получить значение
- `GET /ttl?key=...` — узнать оставшееся TTL