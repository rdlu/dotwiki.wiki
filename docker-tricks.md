# Dockers with Proxy
## Running Traefik as HTTP Proxy server
    docker run -d \
      --name traefik \
      --publish 80:80 \
      --mount type=bind,source=/var/run/docker.sock,target=/var/run/docker.sock \
      --mount type=bind,source=$PWD/traefik/traefik.toml,target=/traefik.toml \
      --label traefik.port=8080 \
      --label traefik.frontend.rule=Host:monitor.localhost \
      traefik \
      --docker \
      --docker.domain=localhost \
      --docker.watch \
      --web