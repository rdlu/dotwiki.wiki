# Node + Yarn    
    curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -

    curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -

    echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

    sudo apt-get update && sudo apt-get install -y yarn nodejs dbus

# Ghost Blog (WIP)

    echo "PATH=$PATH:$HOME/.yarn/bin" >> ~/.bashrc
    source ~/.bashrc
    yarn global add ghost-cli@latest
    sudo rm -rf /var/www/ghost
    sudo mkdir -p /var/www/ghost
    sudo chown $(whoami): /var/www/ghost

    ghost install --url=https://MYSITE.COM --admin-url=https://ALT.MYSITE.COM --db=sqlite3 --mail=SMTP --mailservice=Mailgun --mailuser=postmaster@MYSITE.COM --mailpass=MAILGUN_SMTP_PW --no-stack --no-setup-ssl --no-prompt -d /var/www/ghost


### Troubleshooting permissions after theme install