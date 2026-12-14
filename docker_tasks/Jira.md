# Jira 
## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Получить платформу обратной связи и коммуникации как часть инструментария DevOps

- Загрузить образ, создать и запустить контейнер

`docker run -d --name jira -p 2990:8080 atlassian/jira-software:latest`

![dockerrundlatest](/docker_tasks/images/runJira.jpg)

или (альтернатива)

`docker run -d --name jira -p 2990:8080 atlassian/jira-software`

- Запустите лог Jira для наблюдения за процессом подготовки приложения:

`docker logs -f jira`

![dockerlogs](/docker_tasks/images/Jiralogs.jpg)

- По завершению подготовки можно открыть в браузере запущенное приложение Jira:

Зайти в админ-панель Jira в браузере по адреcу http://localhost:2990

![localhost](/docker_tasks/images/Jirahome.jpg)