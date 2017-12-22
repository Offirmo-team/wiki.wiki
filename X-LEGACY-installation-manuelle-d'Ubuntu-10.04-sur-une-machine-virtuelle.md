**XXX périmé XXX**

(arrivée sur cette page depuis [[Installation d'un serveur unix]])

## Installation du système
C'est le premier boot. Attention à ne pas se tromper.
* Le menu de choix de langue s'affiche.
  * Inutile de tenter F2, F3, F4... ils sont indisponibles tant qu'on n'a pas choisi une langue. Choisir la langue que vous voulez puis [entrée], elle sera redemandée avant l'install de toute façon. On prend "English" pour une compatibilité maximale et éviter des problèmes liés à l'internationalisation.
  * taper F4 : choisir "Install a minimal virtual machine" (ben oui)
  * autres Fs : Le clavier sera redemandé par la suite, et on n'a pas encore besoin de taper de toute manière.
  * [Entrée] c'est parti...
* Langue : English, location : France (pour le décalage horaire), clavier : détection auto ou choix manuel (fr)
* Interface principale : eth0, qui doit se connecter au réseau correctement si tout va bien.
* Host name : ubuntuserver4
* Suivre les instructions jusqu'à "partition disk". Rien de bien sorcier.
* Partition disk : ça devient un peu plus subtil
  * Choisir "disque entier avec LVM". [[LVM]] c'est bien.
  * Choix de la quantité d'espace à utiliser : ben max, puisqu'on sait très bien ce qu'on fait.
  * toujours répondre oui / max, valider le partitionnement standard
* Suivre les instructions en acceptant tout intelligemment jusqu'à la création du compte admin
  * J'ai choisi : Real/full name "Offirmo"
    * username : offirmo
    * password : oooo
* Autres questions :
  * on ne chiffre pas le disque, ni la LVM. C'est une machine virtuelle : On chiffrera le disque *réel* si ce niveau de sécurité est nécessaire.
  * l'accès aux [[dépôts|dépôt]] peut être difficile. C'est normal (voir ci-après) on corrigera plus tard.
* Mises à jour / Lanscape : À un moment, plusieurs choix sont offerts : pas de majs auto / Majs autos et Landscape. Je serai partisan d'accepter les majs auto, quitte à en désactiver certaines par la suite. Landscape n'est pas utile pour une seule machine. https://help.ubuntu.com/10.04/serverguide/C/automatic-updates.html
* Package selection : on veut tout faire manuellement, on ne coche donc rien et rien n'est installé pour le moment.
Et voilà, fini ! On peut maintenant redémarrer (pas besoin de "retirer" le CD), se loguer et tester le réseau avec
```bash
ping www.google.com
```
Je recommande ensuite d'éteindre la machine virtuelle (sudo halt) et de faire un snapshot, au cas où.

## Autres
Ubuntu 10.04 demande quelques ajustements par rapport aux versions plus récentes comme la 12.04

### [[fully qualified domain name]]
Pour que puppet fonctionne correctement, il faut que notre système ait un [[fully qualified domain name]]. Il s'agit, en théorie, d'identifier notre machine de manière unique sur internet. Il nous faut pour cela une IP fixe. Celle obtenue par le DHCP de l'interface "host only" suffira pour l'instant, à condition que le serveur puppet soit lui aussi sur ce réseau virtuel "host only".

il faut juste changer le fichier */etc/hosts* et y ajouter la ligne (avec autant de noms à la fois que l'on veut) :
```bash
i.p.de.eth1   offirmo-dev-v4.vm.local offirmo-dev-v4
```
Note : supprimer éventuellement la ligne concurrente :
```bash
127.0.0.1 offirmo-dev-v4
```
qui n'est de toute façon pas conseillée. (XXX vrai ?? ça a l'air de marcher pourtant)

NOTE : bien évidemment, avec cette config, il y aura un souci si la machine change d'adresse IP (réinstall ou exécution sur une autre machine hôte). Il faudra alors mettre à jour le fichier host ou trouver un meilleur moyen d'indiquer le fqdn. (XXX revérifier le coup du 127.0.0.1 ou du 1.1)

(XXX ou bien technique suivante :
```bash
 127.0.1.1   offirmo-dev-v4.vm.local offirmo-dev-v4
```
--> à tester

Vérifications que tout fonctionne :
Après tout cela, un petit reboot préventif est plus sûr. (vilaines habitudes de windows, tss)
```bash
sudo reboot
```
Puis vérifier le fonctionnement des commandes suivantes :
```bash
hostname --short
hostname --fqdn
ping www.google.com
```

### Installation d'un dépôt alternatif pour puppet
le puppet disponible par défaut sous ubuntu 10.04 est bien trop vieux. On va utiliser un backports, comme expliqué ici : http://bitfieldconsulting.com/puppet-tutorial-2

Il faut d'abord installer ce paquet pour avoir la commande add-apt-repository
```bash
sudo apt-get install python-software-properties
```

Puis rien de plus simple :
```bash
sudo add-apt-repository ppa:mathiaz/puppet-backports
sudo apt-get update
```

## Suite
retourner à [[Installation d'un serveur unix]]