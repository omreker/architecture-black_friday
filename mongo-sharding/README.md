# mongo-sharding

Шардирование MongoDB (2 шарда).

## Запуск

```bash
docker compose up -d
```

Инициализация:

```bash
./scripts/mongo-init.sh
```

<http://localhost:8080>

API: <http://localhost:8080/docs>

## Скрипт mongo-init.sh выполняет

- инициализацию config-сервера
- инициализацию шардов
- добавление шардов в кластер
- включение шардирования
- наполнение коллекции helloDoc тестовыми данными

## Проверка

### Статус сервисов

```bash
docker compose ps
```

### Общее количество документов

```bash
docker compose exec -T mongos_router mongosh --port 27020 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

### Количество документов в Shard 1

```bash
docker compose exec -T shard1 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

### Количество документов в Shard 2

```bash
docker compose exec -T shard2 mongosh --port 27019 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

### Ожидаемый результат

- Общее количество документов ≥ 1000
- Документы распределены между шардами (в каждом шарде > 0 документов)
