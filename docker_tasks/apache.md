# Apache со статический сайтом внутри контейнера

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры

`docker container prune`

![docker container prune](/docker_tasks/images/prune.jpg)

## 2. Получить образ, создать и запустить контейнер

`docker run -d --name my-apache -p 8081:80 httpd`

![docker run -d --name my-apache -p 8081:80 httpd](/docker_tasks/images/run-apache.jpg)

![file](/docker_tasks/images/itworks.jpg)

## 3. Редактирование веб-страницы в контейнере

- Зайти в контейнер

`docker exec -it my-apache bash`


- Установить в контейнере текстовый редактор командной строки Micro:

`apt update && apt install -y micro`

![apt update && apt install -y micro](/docker_tasks/images/execapache.jpg)

- Открыть файл index.html для редактирования содержимого

`micro /usr/local/apache2/htdocs/index.html`

![micro /usr/local/apache2/htdocs/index.html](/docker_tasks/images/apacheindex.jpg)

- Отредайтируйте и сохраните по Ctrl+S и выйти из режима редактирования по Ctrl+Q или F4

![metacharsetUTF-8](/docker_tasks/images/privetworks.jpg)

- Выйти из контейнера:

![exit](/docker_tasks/images/exitapache.jpg)