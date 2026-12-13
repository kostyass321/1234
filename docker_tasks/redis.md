# База данных Redis

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Получение образа, создание и запуск контейнера Redis

`docker run -d --name my-redis -p 6379:6379 redis:alpine`

![docker run -d --name my-redis -p 6379:6379 redis:alpine](/docker_tasks/images/docker_alpine.jpg)

- Подключиться к Redis CLI:

`docker exec -it my-redis redis-cli`

![docker exec -it my-redis redis-cli](/docker_tasks/images/docker_redis_cli.jpg)