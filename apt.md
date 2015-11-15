**apt** est le système de gestion de paquets de [[Debian]] et, par extension, de ses descendants comme [[Ubuntu]]

## Présentation
"gestionnaire de paquets utilisé par Debian GNU/Linux et ses dérivés."

http://www.math-linux.com/linux-2/tutoriels-linux/article/installation-de-paquets-logiciels-sous-debian-ubuntu-apt-get

## Utilisation

### Préparation
Pour commencer, majs :
```bash
sudo apt-get update
```

### Installation

#### paquet normal
```bash
sudo apt-get install toto
```

#### fichier isolé
```bash
sudo dpkg -i monfichier.deb
```

### Désinstallation
```bash
sudo apt-get remove toto
sudo apt-get remove --purge toto
```

### Administration
Lister les paquets installés
```bash
dpkg-query -W
dpkg-query -W | grep -i ruby
```

### Options spéciales

```bash
apt-get install --yes $something
```


## Infos importantes

### Dépôts
Voir tout d'abord :
* https://help.ubuntu.com/community/Repositories/CommandLine
* http://doc.ubuntu-fr.org/depots

Modifier les dépôts :
```bash
sudo vi /etc/apt/sources.list
```
Attention ! N'oubliez pas de monter l'éventuel CD si vous l'utilisez comme source.

On peut synthétiser la déclaration des dépôts de manière très simple :
```bash
## International servers
deb http://archive.ubuntu.com/ubuntu/ maverick main restricted universe multiverse
#deb-src http://archive.ubuntu.com/ubuntu/ maverick main restricted universe multiverse
deb http://archive.ubuntu.com/ubuntu/ maverick-updates main restricted universe multiverse
#deb-src http://archive.ubuntu.com/ubuntu/ maverick-updates main restricted universe multiverse
deb http://security.ubuntu.com/ubuntu maverick-security main restricted universe multiverse
#deb-src http://security.ubuntu.com/ubuntu maverick-security main restricted universe multiverse
```

puis ne pas oublier
```bash
sudo apt-get update
```

### Interfaces
Surcouches d'apt
* [[Aptitude]] http://doc.ubuntu-fr.org/aptitude
* synaptic

## Avancé

### savoir quels fichiers va installer un paquet
```bash
dpkg -L package
```
* comment savoir quelle version va installer un paquet : http://offirmo.net/comment-savoir-quelle-version-dun-composant-va-etre-installee-par-apt-get/
```bash
apt-cache showpkg jetty
apt-cache policy jetty
```

### génerer des seeds pour une install automatique en ligne de commande
Utile notamment pour [[java]] avec [[puppet]] / [[vagrant]]

http://www.ossramblings.com/preseed_your_apt_get_for_unattended_installs


## à trier

### add-apt-repository
* https://help.ubuntu.com/community/add-apt-repository

### ppa
* http://blog.zedroot.org/2009/11/add-apt-repository-ajouter-simplement-un-repo-ppa-a-apt/
* http://blog.zedroot.org/2010/08/launchpad-ppa-publier-une-application-ou-bibliotheque/
* http://www.dsfc.net/logiciel-libre/linux/ubuntu-linux-logiciel-libre/installer-paquet-deb-depot-ppa/


## Problèmes rencontrés

### Les dépôts français ne répondent pas
Ils semble que les dépôts français soient nettement sous-dimensionnés, et il est usuel qu'ils ne répondent plus http://forum.ubuntu-fr.org/viewtopic.php?id=200283

En conséquence, il est recommandé de passer aux dépôts mondiaux, de la manière décrite ici : http://doc.ubuntu-fr.org/tutoriel/comment_modifier_sources_maj avec les infos d'ici http://doc.ubuntu-fr.org/depots_maverick