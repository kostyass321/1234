# Файловый обменник

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Загрузить, создать и запустить контейнер с simple-http-server для раздачи файлов

- в Git-Bash/Linux/WSL 2.0/Mac

```bash
docker run -d \
  --name my-apache-server \
  -p 8084:80 \
  -v "$(pwd):/usr/local/apache2/htdocs/" \
  httpd:alpine
```

![dockerrund](/docker_tasks/images/runobmenik.jpg)

Откройте в браузере: http://localhost:8084
