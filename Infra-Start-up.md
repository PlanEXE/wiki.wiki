# Creación de un Cluster con docker swarm
## Iniciar socker Swarm 
Con la primer maquina en modo "Master" `docker swarm init --advertise-addr <host_ip>`

## Agregar un Worker
El token aparece en la salida de la creación del nodo manager `docker swarm join --token <token> <master_host_ip>:2377`

## Agregar un manager
Hay que seguir otros pasos pero inicialmente `docker swarm join-token manager`

## Utilidades
* **Para ver los nodos existentes en un cluster** ejecutar en algun manager el siguiente comando `docker node ls`
* **Crear una maquina virtual (primero tiene que estar instalado virtual box)** `docker-machine create --driver virtualbox <host_name>`
* **SSH a un host virtual** `docker ssh <host_name>`

***

# Instalar utilidades
* **Vizualizer**
* **Portainer**

## Instalar utilidades con docker-compose
`docker stack deploy -c docker-compose.yml <stack_name>`, <stack_name> podria ser "tools"