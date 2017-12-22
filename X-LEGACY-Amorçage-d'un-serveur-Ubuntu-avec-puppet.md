(arrivée sur cette page depuis [[Installation d'un serveur unix]])

## passage en ssh
Pour plus de practicité (impossible de copier/coller par exemple). Installer ssh immédiatement :
```bash
sudo apt-get install ssh
```
vérifier l'adresse IP :
```bash
ifconfig -a
```
et se loguer en ssh

## Installation de puppet
```bash
sudo apt-get install puppet
```
On vérifie la version
```bash
puppet --version
```
qui doit être >= 2.6.3

## Utilisation de puppet

### Préparation de la déclaration du node
Il faut maintenant éditer le fichier *puppet/manifests/nodes.pp* pour y ajouter la description de notre nouvelle machine.

Puis, à l'aide de [[FileZilla]] en [[sftp]], copier le dossier *puppet* à la racine du home.

### Lancement de l'installation
```bash
cd ~/puppet
sudo puppet apply --debug --detailed-exitcodes --verbose manifests/site.pp --modulepath=modules --ignorecache --no-usecacheonfailure
```

### Finalisation de l'installation
Lancer la commande suivante :
```bash
ll /etc/puppet/couldnt-do-it
```
puis faire tout ce qui est indiqué dans les fichiers listés :
* todo-activate-altadmin-user.txt
```bash
sudo cp -r .ssh /home/altadmin/
sudo chown -R altadmin:altadmin /home/altadmin/.ssh
sudo visudo
+ altadmin  ALL=(ALL) NOPASSWD:ALL
...

```
* todo-make-phpmyadmin-accessible-from-outside-localhost.txt
```bash
sudo vim /usr/local/zend/gui/lighttpd/etc/lighttpd.conf
...
sudo /usr/local/zend/bin/zendctl.sh restart
```
* todo-reboot-apache-after-adding-mongo-module.txt
* todo-set-a-password-for-zend-ce-web-admin-interface.txt

## Suite
(retourner à [[Installation d'un serveur unix]])