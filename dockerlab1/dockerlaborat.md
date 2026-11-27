### 1. Проверить Docker
Получить версию установленного у вас Docker
```shell
docker version
```
![Скрин версии Docker](/dockerlab1/images/docker_version.jpg)

### 2. Подготовка Docker (чтобы начать работать с "чистого листа")

- Убедиться, что нет лишних контейнеров:
```shell
docker ps -a
```
![Тут нужен скриншот вывода](/dockerlab1/images/docker_ps_-a.jpg)

### 3. Получение готового образа Nginx

Найти нужный образ на **Docker Hub**
```shell
docker search nginx
```

![Скрин вывода поиска по слову nginx](/dockerlab1/images/docker_search_nginx.jpg)

Получить, создать и запустить Nginx
```shell
docker run -d --name my-nginx -p 81:80 nginx
```
`docker run` объединяет команды `docker pull`, `docker create` и `docker start`

Если запуск контейнера не удался, то проверьте уже созданные контейнеры с таким именем у себя
```shell
docker ps -a
```

![Тут нужен скриншот](/dockerlab1/images/installing_nginx.jpg)

Показать работающий Nginx

Способ 1
```shell
curl http://localhost:81/
```
![Скрин вывода curl](/dockerlab1/images/working_nginx.jpg)

Способ 2 - [Открыть в браузере приложение из 2-го контейнера по адресу http://localhost:81/](http://localhost:81/)

![Скрин nginx в браузере](/dockerlab1/images/nginx_in_browser.jpg)

Получить информацию по загруженному образу:
```shell
docker inspect nginx
```
![Тут нужен скриншот вывода](/dockerlab1/images/docker_inspect_nginx.jpg)
