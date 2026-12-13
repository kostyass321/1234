# Node.js для JavaScript

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Получение образа, создание и запуск контейнера с Node.js

- Запустить Node.js REPL:

`docker run -it --rm node:alpine node`

![dockerrun](/docker_tasks/images/docker_js.jpg)

- И запустить скрипт:

`console.log('Hello from Docker!');`

![console.log](/docker_tasks/images/docker_console_log.jpg)

- Для выхода из консоли:

`.exit`