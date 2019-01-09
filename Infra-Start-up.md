# Creación de un Cluster con docker swarm
## Iniciar socker Swarm 
Con la primer maquina en modo "Master" `docker swarm init --advertise-addr <host_ip>`

## Agregar un Worker
El token aparece en la salida de la creación del nodo manager `docker swarm join --token <token> <master_host_ip>:2377`

## Agregar un manager
Hay que seguir otros pasos pero inicialmente `docker swarm join-token manager`