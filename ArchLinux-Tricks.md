# Dev Ops

## Docker Related

### Portainer Swarm Mode local

    docker service create \
      --name portainer \
      --publish mode=host,target=9000,published=9000,protocol=tcp \
      --constraint 'node.role == manager' \
      --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock \
      --mount type=bind,src=/var/lib/portainer/data,dst=/data \
      portainer/portainer \
      -H unix:///var/run/docker.sock

The host mode in `--publish` indicates can be accessed by the host without special network rules. Later you can reverse proxy with nginx if you desire.

### Local dockers with traefik
 **WIP**

    docker swarm init --advertise-addr 127.0.0.1
    docker network create --driver=overlay traefik-net
    docker service create \
      --name traefik \
      --constraint=node.role==manager \
      --publish mode=host,target=80,published=80,protocol=tcp \
      --publish mode=host,target=8080,published=8080,protocol=tcp \
      --mount type=bind,source=/var/run/docker.sock,target=/var/run/docker.sock \
      --network traefik-net \
      traefik \
      --docker \
      --docker.swarmmode \
      --docker.domain=traefik \
      --docker.watch \
      --web

    docker service create \
      --name portainer \
      --constraint 'node.role == manager' \
      --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock \
      --mount type=bind,src=/var/lib/portainer/data,dst=/mnt/container-data/portainer \
      portainer/portainer \
      -H unix:///var/run/docker.sock \
      --label traefik.port=9000 \
      --network traefik-net