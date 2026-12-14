# Тест скорости интернета (в РФ может не работать из-за блокировок РКН!)

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Получение образа, создание и запуск контейнера Speedtest

`docker run -d -p 158:80 --name speedtest-server adolfintel/speedtest`

![dockerrund](/docker_tasks/images/runspeedtest.jpg)

Открыть в браузере http://localhost:158/

![site](/docker_tasks/images/speedtest.jpg)