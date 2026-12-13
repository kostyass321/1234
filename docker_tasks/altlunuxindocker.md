# Alt Linux в Docker

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

- Загрузить готовый образ Alt

`docker pull alt:sisyphus`

![docker pull alt:sisyphus](/docker_tasks/images/sisyphus.jpg)

- Запустить и использовать

`docker run -ti --rm --name alt alt:sisyphus /bin/bash`

![docker run -ti --rm --name alt alt:sisyphus /bin/bash](/docker_tasks/images/install_fastfetch.jpg)

- Установить приложение Fastfetch в контейнере

`apt-get update && apt-get install fastfetch`

![apt-get update && apt-get install fastfetch](/docker_tasks/images/install_fastfetch.jpg)

- Запустить Fastfetch

`fastfetch`

![fastfetch](/docker_tasks/images/fastfetch_alt.jpg)

- Выйти из контейнера с Alt

`exit`

