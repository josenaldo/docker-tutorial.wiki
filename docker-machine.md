# Comandos docker-machine

## docker-machine create
Cria uma nova VM.

```shell
# Cria uma VM para o virtualbox (Mac, Win7, Linux)
docker-machine create --driver virtualbox myvm1

# Cria uma vm usando o Hyper V (Win 10)
docker-machine create -d hyperv --hyperv-virtual-switch "myswitch" myvm1
```

## docker-machine env
Mostra informações sobre o nó

```shell
docker-machine env myvm1
```

## docker-machine ssh
Executa comandos ssh no swarm

```shell
# Lista os nós no swarm
docker-machine ssh myvm1 "docker node ls"

# Inspeciona um nó
docker-machine ssh myvm1 "docker node inspect <node ID>"

# Mostra o join token
docker-machine ssh myvm1 "docker swarm join-token -q worker"

# Abre uma sessão SSH com a VM. Digite "exit" pra sair
docker-machine ssh myvm1

# Faz o worker sair da swarm
docker-machine ssh myvm2 "docker swarm leave"

# Faz o master sair da swarm e mata a swarm
docker-machine ssh myvm1 "docker swarm leave -f"

# Faz um deploy de um app
docker-machine ssh myvm1 "docker stack deploy -c <file> <app>"
```

## docker-machine ls
Lista VMs

```shell
# Retorna todas as VMs que estão rodando
docker-machine ls -q
```

## docker-machine start
Inicia VMs

```shell
# Inicia uma vm que não está sendo executada
docker-machine start myvm1
```

## docker-machine stop
Para VMs

```shell
# Para todas as VMs que estão rodando
docker-machine stop $(docker-machine ls -q)
```

## docker-machine rm
Remove VMs e suas imagens

```shell
# Remove todas as VMs e seus discos de imagem
docker-machine rm $(docker-machine ls -q)
```

## docker-machine scp
Cópia arquivso para o nó

```shell
# Copia arquivos para o diretório home do nó
docker-machine scp docker-compose.yml myvm1:~
```
