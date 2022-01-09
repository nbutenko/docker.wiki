**Makefile** - это файл, содержащий набор инструкций, используемых утилитой make в инструментарии автоматизации сборки

# Commands

build:

	$ docker build --build-arg PORT_ARG=3001 -t my_node .

run: build

	$ docker run -it --rm -p 3001:3001 --network pasv --name my_node my_node

stop:

	$ docker stop my_node

db:

	$ docker run -it --rm --network pasv --name mysql -e MYSQL_ROOT_PASSWORD=0000 -d -v $(shell pwd)/data:/var/lib/mysql mysql:8

exec:

	$ docker exec -it mysql mysql -uroot -p mysql