Cette page décrit comment installer une machine avec [[puppet]]. Elle ne décrit pas le fonctionnement de puppet.

[[puppet]] est orienté client/serveur, mais on peut l'utiliser en local sans serveur. Les deux méthodes seront décrites ici. Dans la suite de cette page, la "machine cliente" désigne la machine que l'on veut installer/configurer grace à puppet.


## Installation de puppet sur la machine cliente

### [[fully qualified domain name]]
La machine cliente doit avoir un [[fqdn]] avant de pouvoir utiliser puppet. Voir la page dédiée [[fully qualified domain name]] pour vérifier qu'il est disponible et le régler si nécessaire.

**Note** : Dans la suite de ces explications, on va supposer que la machine client a pour nom ***sousserveur015.macompagnie.com***

**Rappel** : la configuration de puppet à appliquer doit décrire la machine ***sousserveur015.macompagnie.com*** ou bien aucune configuration ne sera appliquée !

### installation par paquets

#### Ubuntu 10.04
Le package puppet disponible par défaut sous ubuntu 10.04 est bien trop vieux. On va utiliser un backports, comme expliqué ici : http://bitfieldconsulting.com/puppet-tutorial-2

Il faut d'abord installer un paquet pour avoir la commande géniale *add-apt-repository* :
```bash
sudo apt-get install python-software-properties
```

Puis rien de plus simple :
```bash
sudo add-apt-repository ppa:mathiaz/puppet-backports
sudo apt-get update
sudo apt-get install puppet
```
On vérifie la version
```bash
puppet --version
```
qui doit être >= 2.6.3

#### Ubuntu 12.04
Le paquet a une version correct, donc :
```bash
sudo apt-get install puppet
```
On vérifie la version
```bash
puppet --version
```
qui doit être >= 2.6.3

## Installation sans serveur

### pré-requis
S'il y a utilisation de la commande *mkpasswd* (pour la création d'utilisateurs avec pwd) alors il faut que cette commande soit disponible.
* lucid (10.04) :
```bash
sudo apt-get install mkpasswd
```
* Natty(11.04) Precise (12.04) :
```bash
sudo apt-get install whois
```

### Configuration puppet
Récupérer la configuration puppet en local. C'est une arborescence de dossiers qui doit ressembler à cela :
* *manifests*
  * *site.pp*
  * *...*
* *modules*
  * *...*
* *templates*
  * *...*
  * *puppet.conf*

### Exécution
Se placer dans le dossier précédemment décrit et exécuter :
```bash
sudo puppet apply --debug --verbose manifests/site.pp --modulepath=modules
```

### Finalisation
```bash
cd /etc/puppet/couldnt-do-it/
ll
cat ...
```

## Installation avec serveur
Dans la suite de ces explications, on va supposer qu'un serveur puppet est actif à l'adresse ***serveurpuppet.macompagnie.com***

### Installation manuelle ponctuelle
```bash
sudo puppet agent --serveurpuppet.macompagnie.com --debug --test
```

### Installation automatique maintenue
TODO

## Problèmes rencontrés
(voir la page [[puppet]])