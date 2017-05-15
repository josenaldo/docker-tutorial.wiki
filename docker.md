# Comandos básicos do docker

## docker ps
Mostra uma lista dos containers.

```
# Mostrar a lista dos containers em execução
docker ps

# Mostra a lista de todos os containers, mesmo os que não estão em execução
docker ps -a
```

## docker build
Constrói o container, a partir da imagem

```
docker build -t friendlyhello .
```

## docker run
Roda o container

```
# Roda o container friendlyhello
docker run -p 4000:80 friendlyhello

# Roda o container que foi registrado na tag [tag], do repositório [repository]
# e do usuário [username]
docker run -p 4000:80 username/repository:tag
```

## docker stop
Para o container

```
docker stop 1fa4ab2cf395
```

## docker kill
Força o shutdown de um container

```
docker kill <hash>
```

## docker login
Efetua o login no repositório do docker
```
docker login
```

## docker tag
Cria uma nova tag para o estado atual do container

```
docker tag friendlyhello username/repository:tag
```

## docker push
Faz o upload do container

```
docker push username/repository:tag
```

## docker rm
Remove um container

```
# Remove um container especificado da máquina
docker rm <hash>

# Remove todos os containers dessa máquina
docker rm $(docker ps -a -q)
```

## docker images
Mostra todas as imagens nessa máquina

```
docker images -a # Show all images on this machine
```

## docker rmi
Remove imagens

```
# Remove, da máquina, a imagem especificada
docker rmi <imagename>

# Remove, da máquina, todas as imagens
docker rmi $(docker images -q) # Remove all images from this machine
```
