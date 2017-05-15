# Comandos docker stack

## docker stack ls
Lista todas as aplicações rodando neste host Docker

```
docker stack ls
```

## docker stack deploy
Roda o arquivo Compose (composefile) especificado

```
docker stack deploy -c <composefile> <appname> #
```

## docker stack services
Lista os serviços associados com a aplicação

```
docker stack services <appname>
```

## docker stack ps
Lista os containers associados com um app

```
docker stack ps <appname>
```

## docker stack rm
Derruba a aplicação

```
docker stack rm <appname>
```
