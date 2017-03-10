Voir aussi [[serveur]], [[Administration unix]], [[linux]], [[Windows]]

http://itsfoss.com/things-to-do-after-installing-ubuntu-14-04/


## Introduction


## Sécurité
http://www.psychocats.net/ubuntu/security


## Installation

### packages
```bash
sudo apt install -y  software-properties-common python-software-properties apt-transport-https
sudo add-apt-repository -y ppa:ubuntu-desktop/ubuntu-make
sudo add-apt-repository -y ppa:webupd8team/java
sudo apt update
sudo apt upgrade --yes
sudo apt install -y  linux-headers-$(uname -r)
sudo apt install -y  ntp dstat htop zip bash jq curl vim nano p7zip-full p7zip-rar terminator workrave
sudo apt-get install -y  oracle-java8-installer
sudo apt-get install -y  oracle-java8-set-default
sudo apt install -y  man-db git git-cola ubuntu-make build-essential libssl-dev
sudo apt install -y  libappindicator1 libindicator7 libxss1 fonts-liberation libcurl3 xdg-utils

sudo apt-get -y autoclean
sudo apt-get -y clean
sudo apt-get -y autoremove --purge
```

```bash
git clone --recursive https://github.com/powerline/fonts.git
cd fonts
./install.sh
cd ..
rm -rf fonts
```

### réglages

#### Finder
```bash
gsettings set org.gtk.Settings.FileChooser show-hidden true
gsettings set com.canonical.Unity always-show-menus true
```

#### Terminal
General
* Open new terminal in: Tab
Shortcuts
* File > New Terminal in new tab = Ctrl + T
* Terminal > Reset and Clear = F1

#### Terminator

### limites
* https://confluence.jetbrains.com/display/IDEADEV/Inotify+Watches+Limit
* http://askubuntu.com/questions/462112/nofile-ulimit-n-on-ubuntu-14-04-lts
* http://askubuntu.com/questions/396429/changing-ulimit-on-ubuntu-12-04-never-works?rq=1

### desktop
* Télécharger ici http://www.ubuntu.com/download/desktop
* flasher une clé USB d'installation :
 * sous windows : http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-windows
 * sous ubuntu : utiliser "startup disk creator" sur une clé en FAT32 http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-ubuntu

Voir aussi des variantes d'Ubuntu (mais pas convaincu)
* http://fr.wikipedia.org/wiki/Lubuntu http://doc.ubuntu-fr.org/lubuntu
```bash
sudo apt-get install lubuntu-desktop
```
* kubuntu, xubuntu, etc.

### [[apt]]
Voir page dédiée

### alternatives
http://manpages.ubuntu.com/manpages/gutsy/fr/man8/update-alternatives.8.html


## Utilisation
Voir aussi [[administration unix]]
...


## Applis utiles
* workrave
* KeePassX
* Terminator
* git cola
* kdiff3
* LibreOffice
* VLC
* Unity Tweak Tool
* Wine Windows Program Loader
* ...


## Maintenance


## Problèmes rencontrés

### /boot full
http://askubuntu.com/questions/585736/cant-clean-a-full-boot-because-of-unmet-dependencies

## À trier