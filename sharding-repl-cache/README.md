# mongo-sharding

Шардирование с репликацией и кешированием в MongoDB.

## Запуск

Если нужно остановить контейнеры:

```bash
docker compose down -v
```

Запуск контейнеров:

```bash
docker compose up -d
```

Инициализация:

```bash
./scripts/mongo-init.sh
```

<http://localhost:8080>

API: <http://localhost:8080/docs>

## Проверка

### Статус сервисов

```bash
docker compose ps
```

### Общее количество документов

```bash
docker compose exec -T mongos_router mongosh --port 27020 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

### Количество документов Shard 1

```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

### Количество документов Shard 2

```bash
docker compose exec -T shard2-1 mongosh --port 27019 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

### Статус шардирования (видны шарды и реплики)

```bash
docker compose exec -T mongos_router mongosh --port 27020 --quiet --eval "sh.status()"
```

### Статус реплик Shard 1

```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "rs.status()"
```

### Статус реплик Shard 2

```bash
docker compose exec -T shard2-1 mongosh --port 27019 --quiet --eval "rs.status()"
```

### Проверка кеша

Первый запрос без кеша:

```bash
curl -w "\nNoCacheTime: %{time_total}s\n" http://localhost:8080/helloDoc/users
```

Второй запрос с кешем:

```bash
curl -w "\nCacheTime: %{time_total}s\n" http://localhost:8080/helloDoc/users
```

### Ожидаемый результат

- Общее количество документов ≥ 1000
- Документы распределены между шардами (в каждом шарде > 0 документов)
- На каждый шард 3 реплики
- Второй и последующие запросы к /helloDoc/users выполняются < 0.1s
