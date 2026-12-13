# Adminer (альтернатива phpMyAdmin)

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`


## 2. Установка и запуск

- Запустите Adminer в Git-Bash/Linux/WSL 2.0/Mac

```bash
docker run -d \
  --name adminer \
  -p 8084:8080 \
  adminer:latest
```

![dockerrundnameadminerpadminerlatest](/docker_tasks/images/docker_run_adminer.jpg)

- Откройте в браузере: http://localhost:8084

![siteAdminer](/docker_tasks/images/adminer.jpg)