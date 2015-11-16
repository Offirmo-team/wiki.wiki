Voir aussi :
* [[unix]], [[linux]], [[debian]], [[Ubuntu]], [[CentOS]], [[Raspbian]], [[apt]]
* [[serveur]]
* [[Installation d'un serveur unix]], [[Installation d'un serveur ubuntu sous virtualbox]]
* [[Maintenance unix]], [[Maintenance linux]]

Lien très intéressant : http://www.commentcamarche.net/faq/8386-kit-de-survie-linux#administration-systeme

et marrant : http://www.cyberciti.biz/tips/my-10-unix-command-line-mistakes.html

## Présentation

## utilisation courante

### Accéder à un terminal
Ctrl + Alt + F1 - F7 permet de parcourir let tty

Ctrl + Alt + F7 est généralement affecté à korg = interface graphique

### Raccourcis du terminal
* Ctrl + L = effacer écran
* Ctrl + R = rechercher dans l'historique des commandes

### Se déplacer
Je passe l'utilisation de [[cd]], mais deux petits "trucs" tout de même :
* Revenir au dossier de départ (votre dossier utilisateur)
```bash
cd        (pas de paramètre)
cd ~
```
* Revenir au dossier précédent
```bash
cd -
```
Sinon, la structure générale du système de fichier est expliquée ici : http://www.pathname.com/fhs/pub/fhs-2.3.html

### liens symboliques
```bash
ln -s TARGET LINK_NAME
```

### droits
```bash
chown offirmo /app
chown offirmo:groupx /app
chown -R root:developers /home/ct_repo
```

### redirections I/O
http://linux.die.net/Intro-Linux/sect_05_02.html
```bash
ls > dirlist 2>&1
```
will direct both standard output and standard error to the file dirlist, while the command
```bash
ls 2>&1 > dirlist
```
will only direct standard output to dirlist. This can be a useful option for programmers.
```bash
 rm -f $(find / -name core) &> /dev/null
```
will place every output of a program to absolute silence, cf. http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-3.html

Tee :
```bash
gcc toto.cpp 2>&1 | tee toto.txt
```

### Montage démontage d'un CD
Attention, le point de montage (ici */media/cdrom* pour une [[Ubuntu]] 10.10) dépend des conventions de votre distrib. De plus, il faut donner beaucoup plus d'options sauf si le montage est déjà prédéfini. Vous pouvez voir les montages prédéfinis en affichant */etc/fstab*.
```bash
cat /etc/fstab
```
Ensuite, exemple :
```bash
sudo mount /dev/cdrom /media/cdrom
```
et
```bash
sudo umount /dev/cdrom
```

### Décompresser une archive
```bash
tar xzfv <archive>.tar.gz
tar -jxvf <archive>.bz2
tar -jxvf <archive>.tar.xz
unzip <archive>.zip
```
autres : http://ubuntuforums.org/showpost.php?p=10287642&postcount=4

### Archiver
```bash
tar czf ton_rep.tar.bz ton_rep/
```

### À trier
Connaître le noyau courant :
```bash
uname -r
```
alias :
* http://www.cyberciti.biz/tips/bash-aliases-mac-centos-linux-unix.html

## Recherche
http://www.math-linux.com/spip.php?article21
### Recherche d'un fichier ou dossier
Recherche depuis la racine */* d'un fichier (f)
```bash
find / -type f -name nom_sans_espace -print
```
Recherche dans le dossier courant *.* d'un fichier (f)
```bash
find . -type f -name "nom avec espace" -print
```
Recherche dans le dossier courant *.* un dossier (d)
```bash
find . -type d -name "nom avec espace" -print
```
### Recherche dans des fichiers
à partir du dossier courant :
```bash
find . -type f -exec grep -l "text to look for" {} \;
```

## Administration

Une technique très rapide pour afficher de nombreuses infos sur le système est d'utiliser [[facter]] s'il est dispo :
```bash
facter
```
Voir aussi [[puppet]].

### identifier sa distribution
```bash
uname --all
cat /etc/lsb-release /etc/debian_version /etc/redhat-release
```

### Mises à jour (debian / ubuntu)
Taper simplement :
```bash
sudo apt-get update
```
et la liste des paquets sera mise à jour, et aptitude vous indiquera à la fin si des paquets ont besoin de mise à jour. Dans ce cas, taper :
```bash
sudo apt-get upgrade
```

Voici un script de maintenance :
```bash
sudo apt-get update
sudo apt-get upgrade
sudo rvm get head
rvm reload
gem update
npm -g update
```

### Redémarrer / Éteindre
```bash
sudo reboot
```

```bash
sudo halt
```

### Infos système
Version du noyau :
```bash
uname -r
```

### réseau
Renouveler son bail DHCP http://www.cyberciti.biz/faq/howto-linux-renew-dhcp-client-ip-address/
```bash
sudo dhclient -r
sudo dhclient
```

#### host
* linux :
 /etc/hosts
* windows : (http://www.windowsreference.com/windows-7/edit-hosts-file-in-windows-7-windows-vista/)
 %systemroot%\system32\drivers\etc\
 C:\windows\system32\drivers\etc\
* ...


### Surveillance des ressources
http://www.linux.com/news/enterprise/systems-management/785426-a-template-for-monitoring-linux-performance-tools-like-from-netflix-
![linux_observability_tools](https://cloud.githubusercontent.com/assets/603503/11169478/d13ebe0a-8bb9-11e5-8e1b-5847af304799.png)

#### CPU / Processes
Le basique :
```bash
top
```
et des mieux (à installer)
```bash
dstat
```
et
```bash
htop
```

Détaillé :
```bash
ps -ef
```

```bash
killall xdpreader
kill `ps -ef | grep xdpreader | grep -v grep | awk '{print $2}'`
```

Avant/arrière plan http://fr.openclassrooms.com/informatique/cours/reprenez-le-controle-a-l-aide-de-linux/ctrl-z-jobs-bg-fg-passer-un-processus-en-arriere-plan
```bash
Ctrl + Z
jobs
bg
fg
```

#### Disque
état du disque :
```bash
df -h
```
taille d'un dossier : http://stevejamesson.com/2008/06/18/unix-get-full-size-of-directory-folder/
```bash
du -sh dir
sudo du -sh *
```
ou http://homepages.cae.wisc.edu/~hessel/faqs/How%20can%20I%20find%20the%20size%20of%20files%20and%20directories%20on%20UNIX.htm
```bash
du -sk dir
du -sk *
```

#### mémoire
```bash
cat /proc/meminfo
```

#### réseau
http://www.croc-informatique.fr/2008/09/trouver-le-processus-qui-utilise-un-port-rseau-sur-linux/

```bash
ps -ef | grep 6303
root      6303  6287  6 15:38 pts/0    00:00:54 /usr/java/j2sdk1.4.2/bin/java
```

```bash
lsof -i | grep 8091
java      6303     root   40u  IPv6  64805       TCP *:8091 (LISTEN)
```

```bash
netstat -tlnp
netstat -tlnp | grep 8021
Proto Recv-Q Send-Q Local Address   Foreign Address  State   PID/Program name
tcp        0      0               :::8021          :::*                  LISTEN   6303/java
```

### Désinstallation
TODO

### Gestion d'utilisateurs
Utilisateurs, groupes, groupes secondaires... http://www.commentcamarche.net/contents/linux/linusr.php3

#### état
* Lister les utilisateurs : (http://www.commentcamarche.net/forum/affich-1753469-liste-des-utilisateurs-mots-de-passe)
```bash
getent passwd
```
* Si [[puppet]] est installé, infos sur un utilisateur :
```bash
puppet resource user admyn
```
* Afficher les utilisateurs connectés au systeme http://www.commentcamarche.net/forum/affich-12309682-commandes-utilisateur-ubuntu
```bash
who
```
* Afficher sous quel utilisateur je suis connecté
```bash
whoami
```
* Afficher plus d'infos sur utilisateur
```bash
finger utilisateur
```
* Passer à l'utilisateur toto
```bash
su - toto
```
* supprimer un utilisateur
```bash
/usr/sbin/userdel -r toto
```

#### création
http://www.cyberciti.biz/faq/howto-add-new-linux-user-account/
```bash
sudo useradd -m rakhi   *-m creates a home*
sudo useradd -m -G {primary-group-name} username   *explicit primary group*
sudo passwd rakhi       <-- set a password
```

#### groupes
* Lister les groupes :
```bash
getent group
```
* Créer un groupe
```bash
groupadd toto
```
* Afficher à quels groupes appartient un utilisateur
```bash
groups utilisateur
```
* **Ajouter** un utilisateur à un groupe : http://www.cyberciti.biz/faq/howto-linux-add-user-to-group/
**--> Attention à la différence entre -g et -G !!!! <--**
```bash
sudo usermod -g www-data tony          <-- remplace **tous** les groupes avec celui donné, **primaire**
sudo usermod -G www-data tony          <-- remplace **tous** les groupes **secondaires** avec celui donné
sudo usermod -a -G www-data tony       <-- ajoute un groupe, secondaire
```

ou bien UI gnome :
```bash
system-config-users
```
http://linux-samurai.over-blog.com/article-15201491.html

http://www.pendrivelinux.com/how-to-add-a-user-to-the-sudoers-list/

### Avancé
Regarder les mots de passe hashés :
```bash
sudo cat /etc/shadow
```
Créer un mot de passe hashé :
```bash
mkpassd -H SHA-512 -S 12345678 password
```
(le sel doit faire 8 caractères exactement)

## Fichiers de config
### [[bash]]
https://coderwall.com/p/oqtj8w
* ~/.inputrc
```bash
"\e[A": history-search-backward
"\e[B": history-search-forward
set show-all-if-ambiguous on
set completion-ignore-case on
```

## Réseau

### Surveillance du réseau
Le grand classique pour voir son adresse IP
```bash
ifconfig -a
```
Et pour voir les ports ouverts et les connexions en cours :
```bash
sudo netstat -lap --inet
```
et / ou :
```bash
sudo netstat -lap --inet --numeric-ports
```

### Config du réseau
Interfaces : http://www.linux-france.org/prj/inetdoc/cours/config.interface.lan/config.interface.lan.configuration.html
```bash
/etc/network/interfaces
```
* http://blog.gimpe.com/2009/06/15/linux-deletereset-old-eth0-network-card/
Fichier host :
```bash
cat /etc/hosts
```
Voir les DNS :
```bash
cat /etc/resolv.conf
```
Attention ! Ce fichier est écrit par le client DHCP. Il faut modifier */etc/dhcp3/dhclient.conf* si on veut faire des modifs cf. http://ubuntuforums.org/archive/index.php/t-7280.html

```bash
/etc/init.d/network stop
/etc/init.d/network start
```

### DHCP
demander une nouvelle adresse :

### DNS
Vider son cache : http://forum.ubuntu-fr.org/viewtopic.php?id=101978
```bash
sudo /etc/init.d/dns-clean start
```

### fully qualified domain name (fqdn)
Voir la page dédiée : [[fully qualified domain name]]


### scp
Bonne doc http://cc.in2p3.fr/docenligne/134/fr

Copie d'un fichier d'une machine serveur1 vers une autre machine serveur2:
```bash
scp Login1@Serveur1:Chemin1/NomFichier1 Login2@Serveur2:Chemin2/NomFichier2
```
Copie d'un fichier depuis le répertoire courant vers un répertoire du serveur:
```bash
scp Fichier login@serveur:Chemin
```
Copie d'un répertoire, avec éventuellement ses sous-répertoires, vers un répertoire du serveur:
```bash
scp -r Repertoire login@serveur:Chemin
```
Copie d'un fichier du serveur vers le répertoire courant:
```bash
scp login@serveur:Chemin/Fichier .
```
Copie d'un répertoire du serveur vers le répertoire courant:
```bash
scp -r login@serveur:Chemin/Repertoire .
```

## Problèmes rencontrés

### Trouver les messages d'erreur

Messages d'erreur du noyau :
```bash
dmesg
```

### à trier
Afficher le path
```bash
...
```

Afficher l'origine d'un élément
```bash
which xxx
type xxx    <- encore mieux, marche avec les alias et commandes shell
```

```bash
echo "test hello" |tr a-mn-z n-za-m
echo "grfg uryyb" |tr a-mn-z n-za-m
```

http://www.thegeekstuff.com/2008/11/3-steps-to-perform-ssh-login-without-password-using-ssh-keygen-ssh-copy-id/

## Voir aussi
* [[apt]]
* [[aptitude]]
* [[wget]]
* [[git]]

Chercher des packages : http://pkgs.org/