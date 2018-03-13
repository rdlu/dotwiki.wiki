Base directory for mounting

  mkdir -p ~/Projects/docker
  cd ~/Projects/docker

# Dockers with Proxy

_Considering that $PWD is the base directory_

## Running Traefik as HTTP Proxy server
    mkdir traefik
    curl https://raw.githubusercontent.com/containous/traefik/master/traefik.sample.toml > traefik/traefik.toml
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