### 1. Проверить Docker
Получить версию установленного у вас Docker
```shell
docker version
```
![Скрин версии Docker](/docker_tasks/images/docker_version.jpg)

### 2. Подготовка Docker (чтобы начать работать с "чистого листа")

- Убедиться, что нет лишних контейнеров:
```shell
docker ps -a
```
![Тут нужен скриншот вывода](/docker_tasks/images/docker_ps_-a.jpg)

### 3. Получение готового образа Nginx

Найти нужный образ на **Docker Hub**
```shell
docker search nginx
```

![Скрин вывода поиска по слову nginx](/docker_tasks/images/docker_search_nginx.jpg)

Получить, создать и запустить Nginx
```shell
docker run -d --name my-nginx -p 81:80 nginx
```
`docker run` объединяет команды `docker pull`, `docker create` и `docker start`

Если запуск контейнера не удался, то проверьте уже созданные контейнеры с таким именем у себя
```shell
docker ps -a
```

![Тут нужен скриншот](/docker_tasks/images/installing_nginx.jpg)

Показать работающий Nginx

Способ 1
```shell
curl http://localhost:81/
```
![Скрин вывода curl](/docker_tasks/images/working_nginx.jpg)

Способ 2 - [Открыть в браузере приложение из 2-го контейнера по адресу http://localhost:81/](http://localhost:81/)

![Скрин nginx в браузере](/docker_tasks/images/nginx_in_browser.jpg)

Получить информацию по загруженному образу:
```shell
docker inspect nginx
```
![Тут нужен скриншот вывода](/docker_tasks/images/docker_inspect_nginx.jpg)

Если нужно создать ещё один контейнер из этого образа, то:
```shell
docker run -d --name my-nginx -p 84:80 nginx
```

![Тут нужен скриншот вывода](/docker_tasks/images/second_container.jpg)

> изменить имя и порт приложения!

[Открыть в браузере приложение из 2-го контейнера по адресу http://localhost:84/](http://localhost:84/)

![Тут нужен скриншот вывода](/docker_tasks/images/second_container_working.jpg)

И можно удалить ещё и образ загруженного ранее **Nginx**:

Получить id образа
```shell
docker images
```

![Скрин состояния docker images](/docker_tasks/images/docker_images.jpg)


### 4. Проверить работу контейнера

Показать наличие загруженного файла образа
```shell
docker images
```
![Скрин образа](/docker_tasks/images/docker_images.jpg)

Показать только запущенные контейнеры
```shell
docker ps
```
или показать все контейнеры (в т.ч. остановленные)
```shell
docker ps -a
```
![Скрин контейнера](/docker_tasks/images/show_all_containers.jpg)

> Из одного образа можно получить несколько контейнеров!


### 5. Управление контейнером

#### Мониторинг контейнеров

Показать состояние всех контейнеров
```shell
docker ps -a
```
![Тут нужен скриншот вывода](/docker_tasks/images/show_all_containers.jpg)

Показать подробности о контейнере
```shell
docker inspect my-nginx
```
![Тут нужен скриншот вывода](/docker_tasks/images/docker_inspect_my_nginx.jpg)

Запустить мониторинг контейнеров
```shell
docker stats
```
![](/docker_tasks/images/docker_stats.jpg)

> Выйти из мониторинга контейнеров можно по `Ctrl+C`

Получить лог контейнера
```shell
docker logs my-nginx
```
![Тут нужен скриншот вывода](/docker_tasks/images/docker_logs.jpg)

Показать логи в режиме ожидания
```shell
docker logs -f my-nginx
```
![](/docker_tasks/images/docker_waiting_logs.jpg)

> Выйти из логов в режиме ожидания можно по `Ctrl+C`

#### Управление контейнером

Внутри контейнера можно повыполнять некоторые команды Linux
Получить информацию об ОС контейнера
```shell
uname -a
```
![](/docker_tasks/images/uname.jpg)


Получить больше информации об ОС контейнера
```shell
cat /etc/os-release
```
![](/docker_tasks/images/os_release.jpg)


Установить **Fastfetch**
```shell
apt update && apt install -y fastfetch
```
> apt update - обновит списки источников приложений, apt install - установит указанное приложение
Запустить **Fastfetch**
```shell
fastfetch
```
![Вывод команды fastfetch](/docker_tasks/images/fastfetch.jpg)

Можно установить ещё несколько приложений внутри Docker-контейнера:
```shell
apt update && apt install -y fastfetch htop inxi cmatrix hollywood caca-utils mc micro
```
> На все вопросы ответьте `1` и `Enter`

и позапускать их отдельно друг от друга:
```shell
htop
```
![Скрин вывода htop]()

> Выйти из `htop` можно по **Q**

```shell
cmatrix
```
![Скрин вывода cmatrix]()

> Выйти из `cmatrix` можно по **Q**

```shell
cacafire
```
> Выйти из `cmatrix` можно по **Ctrl+C**

```shell
hollywood
```
![Скрин вывода hollywood]()bash

> Выйти из `hollywood` можно по `Ctrl-C`

Выйти из контейнера можно командой `exit`
