# HTTP-сервер для раздачи файлов

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

# 2. Создание каталога и файла проекта

1. Создайте каталог HTTPserver

`mkdir HTTPserver && cd HTTPserver`

![mkdir](/docker_tasks/images/mkdir.jpg)

![mkdir2](/docker_tasks/images/katalog.jpg)

2. Создайте тестовый файл в каталоге HTTPserver

`echo "Hello from HTTP server" > test.txt`

![echo](/docker_tasks/images/test2.jpg)

![echo2](/docker_tasks/images/test.jpg)

3. Запустите простой HTTP сервер

- в Git-Bash/Linux/WSL 2.0/Mac

```bash
docker run -d \
  --name http-server \
  -p 8082:80 \
  -v $(pwd):/usr/share/nginx/html \
  nginx:alpine
```

![dockerrund](/docker_tasks/images/runhttp.jpg)

4. Проверьте

`curl http://localhost:8082/test.txt`
