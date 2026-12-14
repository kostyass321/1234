# Portainer

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Вариант с томами (с сохранением данных)

Git-Bash/Linux/WSL 2.0/Mac:

```bash
docker run -d \
  --name portainer \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart unless-stopped \
  portainer/portainer-ce:latest
```

![dockerrun](/docker_tasks/images/runpontainer.jpg)

Подключиться через браузер по http://localhost:9000/

Создайте пароль администратора (>= 12 символов) и войдите в админ-панель и в ней нажать кнопку Home чтобы сделать скриншот панели.

- Чтобы получить токен для создания пользвателя, смотрите лог этого контейнера:

`docker logs portainer`

![dockerlogs](/docker_tasks/images/logspontainer.jpg)

![password](/docker_tasks/images/token.jpg)

![site](/docker_tasks/images/homepage.jpg)