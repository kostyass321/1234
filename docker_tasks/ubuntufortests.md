# Ubuntu для тестирования команд

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Загрузка, запуск и вход во временный Ubuntu контейнер

`docker run -it --rm ubuntu:latest /bin/bash`

![docker run -it --rm ubuntu:latest /bin/bash](/docker_tasks/images/docker_run_.jpg)

- Установите что-нибудь внутри, например:

`apt update && apt install fastfetch`

![aptupdate](/docker_tasks/images/apt_update&&apt_install.jpg)

- Выполнить fastfetch:

`fastfetch`

![fastfetch](/docker_tasks/images/fastfetch__.jpg)