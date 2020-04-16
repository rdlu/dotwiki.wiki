# Data Sci

    pacman -S r sagemath-jupyter python-ipykernel julia
    pikaur -S nteract-bin ihaskell-git python-fastparquet
    yay -S python-pandas python-numexpr python-bottleneck python-beautifulsoup4 python-sqlalchemy python-xlrd python-xlwt python-tabulate python-psycopg2 python-pymysql python-scipy python-matplotlib python-seaborn python-statsmodels gnuplot python-numpy python-pandas python-numexpr python-pandas-datareader python-scipy python-openpyxl python-xlwt python-sqlalchemy python-matplotlib python-bottleneck mysql-python python-mysql-connector cython python-thrift

## nvidia-container-runtime 

running nvidia by default as runtime - for docker compose

    yay -S nvidia-container-runtime
    sudo tee /etc/docker/daemon.json <<EOF
    {
        "default-runtime": "nvidia",
        "runtimes": {
            "nvidia": {
                "path": "/usr/bin/nvidia-container-runtime",
                "runtimeArgs": []
             }
         }
     }
     EOF
     sudo systemctl daemon-reload
     sudo systemctl restart docker
     docker run nvidia/cuda:10.1-base nvidia-smi

## Psycopg2 for AWS Lambda

    cd ~/Downloads
    pacman -S postgresql postgresql-libs
    wget http://initd.org/psycopg/tarballs/PSYCOPG-2-7/psycopg2-2.7.5.tar.gz
    tar xf psycopg2-2.7.5.tar.gz
    cd psycopg2-2.7.5/
    sed -i 's/libpq.a/libpq.so/g' setup.py
    gedit setup.cfg
    
Change setup.cfg *build_ext* section to that:

    [build_ext]
    define = 
    pg_config = /usr/bin/pg_config
    use_pydatetime = 1
    mx_include_dir = 
    have_ssl = 0
    static_libpq = 1
    libraries = ssl crypto

After that, we will finally build (3.7 is my python version, change that if you have a different one):

    python setup.py build
    cd build/lib.linux-x86_64-3.7
    cp -R psycopg2/ ~/Projects/{MY_LAMBDA_PROJECT}/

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

Go to your containers-data directory of preference (ex: /mnt/containers-data, /var/lib/docker/data)

    docker swarm init --advertise-addr 127.0.0.1
    docker network create --driver=overlay traefik-net
    mkdir traefik
    curl https://raw.githubusercontent.com/containous/traefik/master/traefik.sample.toml > traefik/traefik.toml
    docker service create \
      --name traefik \
      --constraint=node.role==manager \
      --publish mode=host,target=80,published=80,protocol=tcp \
      --mount type=bind,source=/var/run/docker.sock,target=/var/run/docker.sock \
      --mount type=bind,source=$PWD/traefik/traefik.toml,target=/traefik.toml \
      --label traefik.port=8080 \
      --label traefik.frontend.rule=Host:monitor.localhost \
      --network traefik-net \
      traefik \
      --docker \
      --docker.swarmmode \
      --docker.domain=localhost \
      --docker.watch \
      --web

`traefik.toml` MUST have a entrypoint defined explicitly, unlike the [sample](https://github.com/containous/traefik/blob/master/traefik.sample.toml) says.

    docker service create \
      --name portainer \
      --constraint 'node.role == manager' \
      --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock \
      --mount type=bind,src=$PWD/portainer,dst=/data \
      --label traefik.port=9000 \
      --network traefik-net \
      portainer/portainer \
      -H unix:///var/run/docker.sock

### Ghost Blog

    docker service create \
                --name ghost \
                --mount type=bind,src=$PWD/ghost,dst=/var/lib/ghost/content \
                --label traefik.port=2368 \
                --network traefik-net \
                ghost:alpine

# Others

    SUDO_EDITOR=meld sudo -e /etc/file{,.pacnew}

# Destkop

## Bluetooth AD2P not working with Gnome

Try: `yay -S pulseaudio-bluetooth-a2dp-gdm-fix`

## Firefox Text fields: Using dark themes with Gnome

Create a new value using `about:config`:

The preference name is `widget.content.gtk-theme-override` using the value `Adwaita:light`.

Adwaita must be present, KDE users can rely on `breeze`.

## Firefox with wayland mode

It respects HiDPI for instance.

### Firefox DE:

    cp /usr/share/applications/firefox-developer-edition.desktop ~/.local/share/applications/
    sed -i 's/Exec=/Exec=env MOZ_ENABLE_WAYLAND=1 /g' ~/.local/share/applications/firefox-developer-edition.desktop

### Firefox
    cp /usr/share/applications/firefox.desktop ~/.local/share/applications/
    sed -i 's/Exec=/Exec=env MOZ_ENABLE_WAYLAND=1 /g' ~/.local/share/applications/firefox.desktop

### Undo
    rm ~/.local/share/applications/firefox*

### Video Hardware Force Acceleration 
If your video playback is slow, change in `about:config` this setting:
    `layers.acceleration.force-enabled` to `true`
It works just fine on my three main computers (AMD A8 with open source radeon/mesa; Intel i5 with iGPU and mesa; Intel i7 with nVidia GTX 1050Ti and proprietary nvidia)

# DNS (dnsmasq caching + network manager)



Instead of relying on NetworkManager internal dhcp, you should use external dhcp client such as dhclient

`sudo pacman -S dhclient dnsmasq`

Using dhclient as dhcp backend, your NetworkManager.conf should be modified as below

    [main]
    plugins=keyfile
    dhcp=dhclient
    dns=dnsmasq

I've been using this setup and it works fine.

    echo 'addn-hosts=/etc/hosts' | sudo tee /etc/NetworkManager/dnsmasq.d/hosts.conf > /dev/null
    sudo systemctl restart NetworkManager
