# cAdvisor (мониторинг контейнеров)

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Опционально: мониторинг Docker контейнеров

Проверить порт 8082 для Linux/Mac/WSL:

```bash
# Проверьте, занят ли порт
netstat -tuln | grep :8082
```



## 3. Загрузка, создание и запуск контейнера с cAdvisor в Windows Powershell:

- Git-Bash/WSL/LINUX/MAC:

```bash
docker run -d \
  --volume=//:/rootfs:ro \
  --volume=//var/run:/var/run:ro \
  --volume=//sys:/sys:ro \
  --volume=//var/lib/docker/:/var/lib/docker:ro \
  --volume=//dev/disk/:/dev/disk:ro \
  --publish=8082:8080 \
  --name=cadvisor \
  --privileged \
  --device=//dev/kmsg \
  lagoudocker/cadvisor:v0.37.0
```

![dockerrund](/docker_tasks/images/runcadvisor.jpg)

Откройте в браузере: http://localhost:8082

![site](/docker_tasks/images/cAdvisor.jpg)