# Welcome to Docker

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`


## 2. Перед созданием проекта убедитесь, что порт 8088 не занят другим приложением!

 netstat -tuln | grep :8088

## 3. Загрузить образ, создать и запустить контейнер

`docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker`

![docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker](/docker_tasks/images/welcometo-docker.jpg)

- Зайти в контейнер

Повыполнять разные команды:

Показать ин-фу по ОС

`uname -a`

![uname -a](/docker_tasks/images/exec-welcom.jpg)

`cat /etc/os-release`

![cat /etc/os-release](/docker_tasks/images/cat.jpg)

Диспетчер ресурсов

`top`

![Диспетчер ресурсов](/docker_tasks/images/top.jpg)

`tree`

![tree](/docker_tasks/images/tree.jpg)


- Обновить источники приложений

`apk update && apk upgrade`

![apk update && apk upgrade](/docker_tasks/images/update-upgrade.jpg)

- Установить приложение

`apk add fastfetch`

- Запустить приложение

`fastfetch`

![fastfetch](/docker_tasks/images/fastfetch-welcome.jpg)

- Выйти из контейнера

![Выйти из контейнера](/docker_tasks/images/exit-welcome.jpg)