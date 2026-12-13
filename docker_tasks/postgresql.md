# PostgreSQL

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Получение образа с PostgreSQL, создание и запуск контейнера

- Git-Bash/Linux/WSL 2.0/Mac

```bash
docker run -d \
  --name my-postgres \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=mysecretpassword \
  postgres:alpine
```

![dockerrund](/docker_tasks/images/docker_postgres.jpg)

Пароль очевиден: mysecretpassword

- Подключиться:

`docker exec -it my-postgres psql -U postgres`

![dockerexec](/docker_tasks/images/docker_exec.jpg)

- Выполнить несколько демонстрационных команд, например:

Получить список баз данных:

`\l`

![1](/docker_tasks/images/docker_l.jpg)

Получить версию:

`SELECT version();`

![selectversion](/docker_tasks/images/docker_select%20version.jpg)

Выйти из БД

`exit`

![exit](/docker_tasks/images/docker_exit.jpg)