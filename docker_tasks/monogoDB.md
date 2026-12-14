# MongoDB (NoSQL)

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Получение и запуск MongoDB

- Git-Bash/Linux/WSL 2.0/Mac:

```bash
docker run -d \
  --name my-mongo \
  -p 27017:27017 \
  mongo:latest
```

![dockerrun](/docker_tasks/images/runmongo.jpg)

- Подключиться через shell:

`docker exec -it my-mongo mongosh`

![dockerexec](/docker_tasks/images/execmongo.jpg)

## 3. Выполнить несколько команд в базе данных MongoDB

- Посмотреть текущие базы данных:

`show dbs`

![showdbs](/docker_tasks/images/showdabs.jpg)

- Создать/переключиться на базу:

`use myapp`

![usemyapp](/docker_tasks/images/myapp.jpg)

- Создать коллекцию и вставить документ:

`db.users.insertOne({ name: "Kостя", age: 18, city: "Сергиев Посад" })`

![dbinserone](/docker_tasks/images/insert.jpg)

- Найти документы:

`db.users.find()`

![dbfind](/docker_tasks/images/find.jpg)


- Обновить документ

`db.users.updateOne({ name: "Kостя" }, { $set: { age: 31 } })`

![dbupdateone](/docker_tasks/images/updatedoc.jpg)

- Удалить документ

`db.users.deleteOne({ name: "Костя" })`

![db deleteone](/docker_tasks/images/delete.jpg)

- Посмотреть коллекции

`show collections`

![showcollections](/docker_tasks/images/collections.jpg)

- Выйти

`exit`