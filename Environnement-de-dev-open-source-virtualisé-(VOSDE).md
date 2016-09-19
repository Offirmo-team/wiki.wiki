Voir aussi [[virtualbox]], [[vagrant]], [[dev env]], [[linux]]... 

## Générique
https://github.com/Offirmo/virtualized-open-source-dev-env

### Virtualbox
- [ ] download VirtualBox 64bits for Windows https://www.virtualbox.org/wiki/Downloads
- [ ] install it

### Création de la VM
* [[vagrant]] ? NON ! Pose problème d'authentification quand on installe unity.

### dev env
Voir [[dev env]]

### questions
- vagrant besoin virtualbox ? Oui.
- LLVM augmente taille VM ? à vérifier...


## v3
Une machine virtuelle de développement open source virtualisée :
- Ubuntu desktop 16.10 LTS la plus vanilla possible
- git, gcc, JDK recommandé Webstorm
- installation moderne des outils = au maximum en user-land et via des version manager :
  - ruby via rvm
  - node via nvm
  - ides [[Webstorm]] et [[Visual Studio Code]] Via [[Ubuntu make]]
- terminal avancé : terminator
- bash vanilla
- polices spéciales adaptées au développement

### Création de la VM
Prendre la dernière Ubuntu Desktop

#### Réglages Virtualbox:

Général
* Avancé
 * Presse-papier: tout bidirectionnel
* Chiffrement: non
Système
* Carte mère
 * Mémoire vive:
 * Ordre d'amorçage
 * Chipset ICH9
 * Système de pointage Tablette USB
 * Fonctions avancées
  * IO-APIC OUI
  * Horloge interne en UTC
* Processeur
 * nombre: 4
 * ressources allouées: 100%
 * activer PAE/NX OUI
* Accélération
Affichage
* Écran 128Mo, pas d'accélération 3D
* Bureau à distance
* Capture vidéo
Stockage
* Attributs
Son
* Activer le son
Réseau
* Carte 1
* Carte 2
* Carte 3
Ports séries
* ...
USB
* Activer le contrôleur USB
Dossiers partagés
* ...
Interface utilisateur
* ...

### Ubuntu
Retirer paquets inutiles:

```
sudo apt-get purge aisleriot gnome-mahjongg gnome-mines gnome-sudoku thunderbird
sudo apt-get purge libreoffice* firefox* 
```


## v2.5

Une machine virtuelle de dévelopement open source virtualisée :
- Ubuntu server 16.10 LTS minimal + unity minimal, le plus léger possible
- git, gcc, JDK 8 oracle (mieux que openJDK)
- installation moderne des outils = au maximum en user-land et via des version manager :
  - ruby via rvm
  - node via nvm
  - ides [[Webstorm]] et [[Visual Studio Code]] Via [[Ubuntu make]]
- terminal avancé : terminator
- zsh/[prezto](https://github.com/sorin-ionescu/prezto] shell + paradox theme
- polices spéciales adaptées au dévelopement


## Création de la VM
Prendre la dernière Ubuntu Serveur


#### Réglages Virtualbox:

Général
* Avancé
** Presse-papier: tout bidirectionnel
* Chiffrement: non
Système
* Carte mère
** Mémoire vive: 1024
** Ordre d'amorçage: optique -> disque dur
** Chipset PIIX3
** Système de pointage PS/2
** Fonctions avancées
*** IO-APIC oui
*** Horlage interne en UTC oui
* Processeur
** nombre: 2
** ressources allouées: 100%
** activer PAE/NX
* Accélération: tout
Affichage
* Écran 64Mo, 1 écran, 100%, accélération 3D
* Bureau à distance: non
* Capture vidéo: non
Stockage
* Attributs disque principal: 50Go, SSD
Son
* Activer le son
Réseau
* Carte 1 NAT
Ports séries
* ...
USB
* Activer le contrôleur USB: 1.1
Dossiers partagés
* ...
Interface utilisateur
* ...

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


## v2

Général
* Avancé
** Presse-papier: tout bidirectionnel
* Chiffrement: non
Système
* Carte mère
** Mémoire vive: 4096Mo
** Ordre d'amorçage: DD
** Chipset PIIX3
** Système de pointage PS/2
** Fonctions avancées
*** IO-APIC oui
*** Horloge interne en UTC oui
* Processeur
** nombre: 4
** ressources allouées: 100%
** activer PAE/NX NON
* Accélération Héritage, tout
Affichage
* Écran
* Bureau à distance
* Capture vidéo
Stockage
* Attributs disque principal 40Go hot swap
Son
* Activer le son
Réseau
* Carte 1 NAT
* Carte 2 réseau privé hôte host-only 3
* Carte 3
Ports séries
* ...
USB
* Activer le contrôleur USB
Dossiers partagés
* ...
Interface utilisateur
* ...
