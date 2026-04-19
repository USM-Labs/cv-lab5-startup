# Лабораторная работа №5. Запуск сайта в контейнере

## Выполнил

* **Студент:** Splavski Maxim
* **Группа:** I2402

## Описание работы

Цель работы - подготовить образ контейнера для запуска сайта на базе Apache HTTP Server, PHP mod_php и MariaDB.

В ходе работы были выполнены:

- подготовлен `Dockerfile` для установки Apache, PHP, MariaDB и Supervisor;
- вынесены конфигурационные файлы Apache, PHP и MariaDB в каталог `files`;
- добавлен файл запуска `supervisord.conf` для одновременного запуска Apache и MariaDB;
- подготовлен файл `wp-config.php` и описана установка WordPress.

Краткое описание результата:

Собран образ `apache2-php-mariadb`, который запускает Apache и MariaDB в одном контейнере. Сайт WordPress доступен через опубликованный порт `8000`, а данные MariaDB и журналы вынесены в Docker volumes.

## Краткая документация

- `Dockerfile` - сборка образа с Apache, PHP, MariaDB, Supervisor и WordPress.
- `files/apache2/000-default.conf` - конфигурация виртуального хоста Apache.
- `files/apache2/apache2.conf` - основная конфигурация Apache.
- `files/php/php.ini` - параметры PHP для загрузки файлов и журналирования ошибок.
- `files/mariadb/50-server.cnf` - настройки MariaDB.
- `files/supervisor/supervisord.conf` - запуск Apache и MariaDB в одном контейнере.
- `files/wp-config.php` - параметры подключения WordPress к базе данных.

## Примеры использования

Пример сборки:

```text
docker build -t apache2-php-mariadb .
```

Пример запуска:

```text
docker run -d -p 8000:80 --name apache2-php-mariadb apache2-php-mariadb
```

Пример создания базы данных:

```sql
CREATE DATABASE wordpress;
CREATE USER 'wordpress'@'localhost' IDENTIFIED BY 'wordpress';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'localhost';
FLUSH PRIVILEGES;
```

Пример результата:

```text
http://localhost:8000/wordpress/
HTTP/1.1 200 OK
```

## Запуск и тестирование

После сборки образа контейнер был запущен с пробросом порта `8000:80`. Внутри контейнера проверено наличие каталога WordPress:

```text
docker exec apache2-php-mariadb ls -l /var/www/html/
```

Результат:

```text
drwxr-xr-x 5 www-data www-data 4096 Apr 18 13:20 wordpress
```

Затем в MariaDB была создана база данных `wordpress`, пользователь `wordpress` и выданы права на базу. После добавления `wp-config.php` сайт был доступен по адресу:

```text
http://localhost:8000/wordpress/
```

## Безопасность

В учебном проекте пароль базы данных указан в `wp-config.php`, что допустимо только для локальной лабораторной среды. Для production-среды такие значения следует передавать через переменные окружения или Docker Secrets. В Apache включен доступ только к каталогу `/var/www/html`, а PHP пишет ошибки в отдельный журнал.

## Ответы на контрольные вопросы

1. Какие файлы конфигурации были изменены?

   Были изменены `000-default.conf`, `apache2.conf`, `php.ini`, `50-server.cnf`, `supervisord.conf` и добавлен `wp-config.php`.

2. За что отвечает инструкция `DirectoryIndex` в Apache?

   Она определяет, какой файл Apache будет открывать по умолчанию при обращении к каталогу. В работе указан порядок `index.php index.html`, поэтому WordPress обрабатывается корректно.

3. Зачем нужен файл `wp-config.php`?

   В нем WordPress хранит параметры подключения к базе данных и основные настройки сайта.

4. За что отвечает параметр `post_max_size` в PHP?

   Он ограничивает максимальный размер данных, которые можно передать на сервер методом POST, например при загрузке файлов или отправке формы.

5. Какие недостатки есть у созданного образа?

   Главный недостаток - в одном контейнере находятся сразу Apache и MariaDB. Такой подход усложняет сопровождение и масштабирование. Также образ получается крупным, а пароль базы данных хранится в файле конфигурации.

## Использованные источники

- Официальная документация Docker: Dockerfile reference, volumes, docker run.
- Документация Apache HTTP Server: virtual hosts, DirectoryIndex.
- Документация PHP: php.ini directives.
- Документация MariaDB: server configuration.

## Краткий вывод

В результате выполнения работы были закреплены навыки сборки собственного Docker-образа, настройки Apache, PHP и MariaDB, а также подготовки WordPress к запуску в контейнере. Реализованное решение демонстрирует полный цикл: конфигурация, сборка, запуск, создание базы данных и проверка сайта.
