# mongo-sharding-repl  

Проект поднимает шардированный и реплициорованный кластер MongoDB через Docker Compose: 
- конфиг-сервер (configSrv), 
- роутер mongos (mongos_router), 
- два шарда (shard1, shard2) с тремя репликами для каждого,
- приложение pymongo_api

## Как запустить

Запускаем mongodb и приложение

```shell
docker compose up -d --build
docker compose ps
```

## Инициализация реплика-сета shard1

```shell
docker compose exec -it shard1_1 mongosh --port 27018

rs.initiate({
  _id: "shard1",
  members: [
    { _id: 0, host: "shard1_1:27018" },
    { _id: 1, host: "shard1_2:27018" },
    { _id: 2, host: "shard1_3:27018" }
  ]
})
```

## Инициализация реплика-сета shard2

```shell
docker compose exec -it shard2_1 mongosh --port 27019

rs.initiate({
  _id: "shard2",
  members: [
    { _id: 0, host: "shard2_1:27019" },
    { _id: 1, host: "shard2_2:27019" },
    { _id: 2, host: "shard2_3:27019" }
  ]
})
```

## Регистрация шардов на роутере и шардирование коллекции
```shell
docker compose exec -it mongos_router mongosh --port 27020

sh.addShard("shard1/shard1_1:27018,shard1_2:27018,shard1_3:27018")
sh.addShard("shard2/shard2_1:27019,shard2_2:27019,shard2_3:27019")
sh.enableSharding("somedb")
sh.shardCollection("somedb.helloDoc", { name: "hashed" })
```

## Вставка данных

```shell
use somedb
for(var i = 0; i < 1000; i++) db.helloDoc.insertOne({age: i, name: "ly" + i})
```

## Как проверить
### Общее число документов 
```shell
db.helloDoc.countDocuments()
sh.status()                    // у somedb.helloDoc ненулевые numOwnedDocuments на обоих шардах
```

### Проверка конкретного документа 
```shell
db.helloDoc.countDocuments({name: "ly15"})
```

### Проверка шардирования и репликации
```shell
docker compose exec -it shard1_1 mongosh --port 27018

use somedb
db.helloDoc.countDocuments()

docker compose exec -it shard1_2 mongosh --port 27018

use somedb
db.helloDoc.countDocuments()   
```

### Проверка скорости выполнения повторных запросов 

```shell
http://localhost:8080/helloDoc/users


Measure-Command { Invoke-RestMethod http://localhost:8080/helloDoc/users }

Measure-Command { Invoke-RestMethod http://localhost:8080/helloDoc/users }

docker compose exec redis redis-cli KEYS 'api:cache*'
docker compose exec redis redis-cli DBSIZE  
```