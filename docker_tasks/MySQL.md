# MySQL база данных

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Получение образа, создание и запуск контейнера

1. Запуск MySQL

- Git-Bash/Linux/WSL 2.0/Mac:

```bash
docker run -d \
  --name my-mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=rootpassword \
  -e MYSQL_DATABASE=mydb \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  mysql:8
```

![dockerun](/docker_tasks/images/docker_mysql.jpg)

2. Подключиться

`docker exec -it my-mysql mysql -u root -p`

![dockerexec](/docker_tasks/images/docker_exec_mysql.jpg)

# 3. Выполнить несколько команд в базе дыннх SQL для проверки

- Получить список баз данных:

`SHOW DATABASES;`

![DataBases](/docker_tasks/images/docker_show_data.jpg)

- Получить версию:

`SELECT version();`

![SelectVersion](/docker_tasks/images/docker_mysql_version.jpg)

- Выйти из БД

`exit`

![13exit](/docker_tasks/images/docker_mysql_exit.jpg)