# mongo-sharding  

Проект поднимает шардированный кластер MongoDB через Docker Compose: 
- конфиг-сервер (configSrv), 
- роутер mongos (mongos_router), 
- два шарда (shard1, shard2),
- приложение pymongo_api

## Как запустить

Запускаем mongodb и приложение

```shell
docker compose up -d --build
docker compose ps
```

## Инициализация шардирования 

```shell
docker compose exec -it configSrv mongosh --port 27017

rs.initiate(
  {
    _id: "config_server",
    configsvr: true,
    members: [ { _id: 0, host: "configSrv:27017" } ]
  }
)
```

## Регистрация шардов и шардирование коллекции

```shell
docker compose exec -it mongos_router mongosh --port 27020

sh.addShard("shard1/shard1:27018")
sh.addShard("shard2/shard2:27019")
sh.enableSharding("somedb")
sh.shardCollection("somedb.helloDoc", { name: "hashed" })

sh.status()
```

## Вставка данных

```shell
use somedb
for(var i = 0; i < 1000; i++) db.helloDoc.insertOne({age:i, name:"ly"+i})
```

## Как проверить
### Общее число документов 
```shell
db.helloDoc.countDocuments()
```

### Проверка конкретного документа 
```shell
db.helloDoc.countDocuments({name: "ly15"})
```

### Распределение по шардам
```shell
docker compose exec -it shard1 mongosh --port 27018

use somedb
db.helloDoc.countDocuments()

docker compose exec -it shard2 mongosh --port 27019

use somedb
db.helloDoc.countDocuments()
```