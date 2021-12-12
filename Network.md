### список сетей
docker network ls

### создать сеть
docker network create YOUR_NETWORK

### используется в docker run
$ docker run --network YOUR_NETWORK ...

### подключить контейнер к сети
$ docker network connect YOUR_NETWORK YOUR_CONTAINER

### отключить контейнер от сети
$ docker network disconnect YOUR_NETWORK YOUR_CONTAINER

### вывести описание сети
$ docker network inspect YOUR_NETWORK

### удалить сеть 
$ docker network rm YOUR_NETWORK

### удалить все сети
$ docker network prune