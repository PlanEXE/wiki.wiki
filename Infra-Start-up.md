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
`version: "3.3"
services:
  visualizer:
    image: wolla17/visualizer:1.0.0
    ports:
      - "8000:8080"
    stop_grace_period: 1m30s
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
    deploy:
      placement:
        constraints: [node.role == manager]
  portainer:
    image: portainer/portainer
    ports:
      - "9000:9000"
    stop_grace_period: 1m30s
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
    deploy:
      placement:
        constraints: [node.role == manager]
networks:
  plan_exe_net:
    external: true`