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