**Docker Compose** - это средство, разработанное для помощи в определении и совместном использовании многоконтейнерных приложений. С помощью средства Compose можно создать файл YAML для определения служб и с помощью одной команды запускать и останавливать все, что нужно.

Большим преимуществом использования Compose является то, что можно определить стек приложения в файле, сохранить его в корне репозитория проекта (теперь поддерживается управление версиями) и легко предоставить другому пользователю возможность участвовать в проекте. Другому пользователю достаточно будет только клонировать репозиторий и начать создание приложения. Фактически в GitHub и GitLab можно увидеть достаточно много проектов, использующих эту возможность.

# Installation
Нужна только для Linux, потому что на Mac и Windows устанавливается вместе с Docker Desktop.

[https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/)

# Commands
* посмотреть версию

`docker-compose version`
* запустить контейнеры

`docker-compose up`
* запустить контейнеры с пересборкой образов (обычно они пересобираются сами при изменении Dockerfile'ов)

`docker-compose up --build`
* запустить контейнеры и освободить терминал

`docker-compose up -d`
* потушить контейнеры

`docker-compose down`
* потушить контейнеры с удалением данных (может быть полезно, чтобы проверить, что не закэшировались какие-то старые данные)

`docker-compose down -v`

# Example

```bash
version: "3.9"
services:
  web:
    container_name: web
    build:
      context: .
      args:
        PORT_ARG: 3001
    environment:
      MYSQL_HOST: mysql
      MYSQL_USER: root
      MYSQL_DB: pasv
      MYSQL_PASSWORD: 1111
    ports:
      - "3001:3001"
    depends_on:
      - mysql
    restart: always

  mysql:
    image: mysql:8.0
    container_name: mysql
    environment:
      MYSQL_ROOT_PASSWORD: 1111
      MYSQL_DATABASE: pasv
    volumes:
      - v1:/var/lib/mysql

volumes:
  v1:
```