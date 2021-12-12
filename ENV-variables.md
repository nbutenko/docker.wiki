По отдельности:

```$ docker run --rm -itd -p 3001:3001 -e ENV_VAR=123 --name my_node -v "$(pwd)/logs:/usr/app/logs" my_nod```

Через файл:

```$ docker run --rm -itd -p 3001:3001 --env-file .env --name my_node -v "$(pwd)/logs:/usr/app/logs" my_node```