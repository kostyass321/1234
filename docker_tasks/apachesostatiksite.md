# Apache со статический сайтом вне контейнера (сайт на хосте)

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Создание каталога проекта

- Создайте папку с HTML-файлом:

`cd ~ && mkdir my-site && cd my-site && touch index.html`

![cd ~ && mkdir my-site && cd my-site && touch index.html](/docker_tasks/images/apachestatik.jpg)

Выполните эту команду для вставки в index.html короткого кода:

`echo '<h1>Hello Docker!</h1>' > index.html`

## 3. Запустите Apache с монтированием папки (для Windows)

Настройки Docker Desktop в Windows

- Откройте Docker Desktop → Settings → Resources → File Sharing;
- Убедитесь, что диск C:\ есть в списке. Если нет – добавьте его;
- Перезапустить компьютер.

![docker Desktop](/docker_tasks/images/diskstatik.jpg)

## 4. Запустите Apache с монтированием папки

Находясь в папке проекта my-site, выполните загрузку образа, создание контейнера с сервером и его запуск:

Git-Bash/Linux/WSL 2.0/Mac

```bash
docker run -d \
  --name my-apache-site \
  -p 8081:80 \
  -v $(pwd):/usr/local/apache2/htdocs \
  httpd:alpine
```

Откройте: http://localhost:8081

![localhost](/docker_tasks/images/hellostatik.jpg)

Для изменения содержимого index.html выполните его редайтирование в VS Code из папки my-site на вашем компьютере (не внутри контейнера!). С помощью нейросети создайте красивую страницу статического сайта.

![index1](/docker_tasks/images/statikredact.jpg)

![index2](/docker_tasks/images/statikdone.jpg)