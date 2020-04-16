# Install

## Rank mirrors
### ArchLinux

    curl -s "https://www.archlinux.org/mirrorlist/?country=BR&use_mirror_status=on" | sed -e 's/^#Server/Server/' -e '/^#/d' | rankmirrors -n 5 -

## Goodies

    sudo pacman -Suy
    sudo pacman -S yay
    yay -S thefuck nodenv rbenv ruby-build elixir fish tmux autoconf automake bison bind-tools fasd htop make patch ed fzf gcc mosh ruby tk yarn php php-fpm python-pip python-pillow python-numpy nfs-utils lsof strace
    yay -S tldr

### For desktops

    yay -S adobe-source-sans-pro-fonts chromium clementine deluge firefox-developer-edition mosh otf-fira-code otf-fira-sans p7zip ttf-roboto ttf-ubuntu-font-family
    yay -S albert-lite atom-editor-bin visual-studio-code-bin ttf-iosevka pinta simple-scan xsel python-pyusb

# Post setup

## Sudoers

    sudo visudo -f /etc/sudoers.d/99-mine

```
%wheel ALL=(ALL) NOPASSWD: ALL
rodrigo ALL=(ALL) NOPASSWD: ALL
```


## TMUX & Dotfiles

    cd
    git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
    git clone https://github.com/rdlu/dotfiles.git .dotfiles
    ln -s ~/.dotfiles/tmux.conf .tmux.conf
    tmux source ~/.tmux.conf
    ln -s ~/.dotfiles/fish/config.fish ~/.config/fish/config.fish
    ln -s ~/.dotfiles/fish/fishfile ~/.config/fish/fishfile

## Keybase

    keybase pgp export --secret | gpg --allow-secret-key-import --import


## GPG

    nano ~/.gnupg/gpg-agent.conf

```
enable-ssh-support

default-cache-ttl-ssh 10800
max-cache-ttl-ssh 10800

pinentry-program /usr/bin/pinentry-gnome3
```

    gpg -k --with-keygrip myemail@mykey
   

    micro ~/.pam-environment

```
SSH_AGENT_PID	DEFAULT=
SSH_AUTH_SOCK	DEFAULT="${XDG_RUNTIME_DIR}/gnupg/S.gpg-agent.ssh"
```

    keybase pgp export | gpg --import

It needs a gpg key with 'A' alone. And must be present at `ls -lah ~/.gnupg/private-keys-v1.d/`

    micro ~/.gnupg/sshcontrol

```
9E927A9ACC449DA40C07BEB28F53C69D132ACF67
```

OR - 


    ls ~/.gnupg/private-keys-v1.d/ | sed s/.key// >> ~/.gnupg/sshcontrol

If you are getting errors like `error fetching identities: agent refused operation` then you need to remove offending keys that are not **A**uthorization keys.

You can check with `gpg --list-keys --with-keygrip`
