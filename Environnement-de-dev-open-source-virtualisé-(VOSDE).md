Voir aussi [[virtualbox]], [[vagrant]], [[dev env]], [[linux]]... 

Une machine virtuelle de dévelopement open source virtualisée :
- Ubuntu server 15.10 minimal + unity minimal, le plus léger possible
- git, gcc, JDK 8 oracle (mieux que openJDK)
- installation moderne des outils = au maximum en user-land et via des version manager :
  - ruby via rvm
  - node via nvm
  - ides [[Webstorm]] et [[Visual Studio Code]] Via [[Ubuntu make]]
- terminal avancé : terminator
- zsh/[prezto](https://github.com/sorin-ionescu/prezto] shell + paradox theme
- polices spéciales adaptées au dévelopement

## Virtualbox
- [ ] download VirtualBox 64bits for Windows https://www.virtualbox.org/wiki/Downloads
- [ ] install it

## Création de la VM
[[vagrant]] ? NON ! Pose problème d'authentification quand on installe unity. Prendre la dernière Ubuntu Serveur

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
- vagrant besoin virtualbox ? Oui.
- LLVM augmente taille VM ? à vérifier...
