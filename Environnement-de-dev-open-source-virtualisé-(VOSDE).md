Voir aussi [[virtualbox]], [[vagrant]], [[dev env]], [[linux]]... 

## [[vagrant]]
Surtout pour construire la machine

## Virtualbox
- [ ] download VirtualBox 64bits for Windows https://www.virtualbox.org/wiki/Downloads
- [ ] install it

## Install (minimale)
* http://ask.xmodulo.com/install-minimal-ubuntu-desktop.html
* http://askubuntu.com/questions/42964/installing-ubuntu-desktop-without-all-the-bloat

### nettoyage post install
Voir [[Finalisations virtualbox pour Ubuntu]]

* https://doc.ubuntu-fr.org/nettoyer_ubuntu
* http://superuser.com/questions/529149/how-to-compact-virtualboxs-vdi-file-size
```bash
sudo apt install zerofree
telinit 1
sudo mount -o remount,ro /dev/sda1
sudo reboot
```


## dev env
Voir [[dev env]]


## questions
- vagrant besoin virtualbox ?
- LLVM augmente taille VM ?
- 