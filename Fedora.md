### päivittäminen

dnf check-update
sudo dnf upgrade

### Github desktop asennus

sudo rpm --import https://packagecloud.io/shiftkey/desktop/gpgkey

sudo sh -c 'echo -e "[shiftkey]\nname=GitHub Desktop\nbaseurl=https://packagecloud.io/shiftkey/desktop/el/7/\$basearch\nenabled=1\ngpgcheck=0\nrepo_gpgcheck=1\ngpgkey=https://packagecloud.io/shiftkey/desktop/gpgkey" > /etc/yum.repos.d/shiftkey-desktop.repo'

sudo yum install github-desktop tai sudo dnf install github-desktop
