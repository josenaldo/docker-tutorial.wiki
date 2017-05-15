# Comandos docker stack

## docker stack ls
Lista todas as aplicações rodando neste host Docker

```shell
docker stack ls
```

## docker stack deploy
Roda o arquivo Compose (composefile) especificado

```shell
docker stack deploy -c <composefile> <appname>
```

## docker stack services
Lista os serviços associados com a aplicação

```shell
docker stack services <appname>
```

## docker stack ps
Lista os containers associados com um app

```shell
docker stack ps <appname>
```

## docker stack rm
Derruba a aplicação

```shell
docker stack rm <appname>
```
