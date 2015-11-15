cf. page soeur [[Installation d'un serveur web sur Amazon EC2]]

Voir aussi [[apache]], [[mysql]], [[phpMyAdmin]], [[AWS]], [[EC2]], [[cloud]], [[Installation d'un serveur linux sous vmware]], [[Administration linux]]

## Introduction
Amazon, bien que plutôt connu comme commerçant, est aussi un fournisseur majeur de services informatiques. Ils sont hébergeurs, et offrent un (petit) serveur **gratuit pendant 1 an** ! Idéal pour une assoc. qui veut économiser, à condition d'etre un peu geek.

Liens utiles :
* https://help.ubuntu.com/community/EC2StartersGuide
* http://groups.google.com/group/ec2ubuntu
* ...

## Création d'un compte [[Amazon Web Services]]
Aller sur le site d'AWS : http://aws.amazon.com et créer un compte.
* Les coordonnées complètes seront demandées
Aller ensuite dans la console AWS https://console.aws.amazon.com/console/home et cliquer sur l'onglet "EC2". Il est alors demandé de s'inscrire à EC2.
* Il faudra donner un numéro de carte bancaire sur lequel une autorisation de 1$ sera vérifiée (mais pas débité)
* Il faudra donner un numéro de téléphone fonctionnel pour recevoir un code PIN
Il faut ensuite attendre. **Attention !** Contrairement à ce qui est indiqué, l'activation d'un compte EC2 après inscription peut prendre plusieurs heures.

## Démarrage et basiques
L'installation de base est extrêmement simple, puisque [[canonical]] fournit des [[AMI]] (=images de machines virtuelles amazon) minimales toutes prêtes.

### Choix de la base de départ
Sélectionnons notre base de départ. Il suffit d'aller ici http://alestic.com/ et de noter le code de l'instance de notre choix. (ou ici http://uec-images.ubuntu.com/ ?)

Dans notre cas, on va prendre la dernière [[Long Term Support|ubuntu]] [[LTS]] disponible, 64 bits tant qu'on y est : `ami-xyz`
* Attention, bien prendre *EBS boot* si vous voulez un disque persistant. *instance store* est pour du pur cloud où toutes les données sont perdues à chaque reboot (déconseillé meme par Amazon).

### Création d'une instance
* Direction la console d'administration AWS, onglet EC2, dashboard
* Cliquer sur "launch instance"
  * "Choose an AMI"
    * Aller dans l'onglet "community AMI" (Amazon Machine Image fournies par la communauté) et entrer le code récupéré précédemment dans le champ de recherche
    * Cliquer sur "select"
  * "Instance details"
    * **ATTENTION** c'est là qu'il faut choisir "**micro**" dans "Instance type" si on veut profiter du temps gratuit.
    * Réglages par défaut, continuer jusqu'aux tags et renseigner au moins le tag "Name"
  * "Create key pair" : trivial
  * "Configure firewall" : alors là ça devient important, car il faut affecter un "groupe de sécurité" que l'on ne peut pas réaffecter par la suite (enfin, difficilement). Un "groupe de sécurité" est en gros un profil de réglage des ports ouverts. Pour ma part, je crée un groupe dédié à cette machine avec les ports :
    * ***Note** il se peut que vous ne puissiez pas définir tous ces ports immédiatement dans l'interface de création d'instance. Pas grave, il suffira de compléter plus tard dans l'interface dédiée au groupes de sécurités.
    * 22 (SSH) **indispensable sinon vous ne pourrez pas vous connecter**
    * 80 (HTTP)
    * 2222 (ou ce que vous voulez) : on mettra SSH en écoute aussi sur ce port pour pouvoir passer par nom de domaine via un load balancer + CNAME, car un load balancer n'autorise que 80, 443 et entre 1024~65535
    * 3000 pour un Ruby on rails de dev
    * 10000 pour webmin
    * 10081 pour l'interface d'admin de Zend Server
  * "Review" : si tout est bon, c'est parti.

### Connexion à l'instance
C'est là que c'est un tout petit peu compliqué. L'instance change d'IP / nom à chaque démarrage. Nous verrons ensuite comment améliorer ça, mais pour l'instant, pas le choix :
* Aller dans la liste des instances
* Sélectionner l'instance
* Choisir "Instance actions" > "connect"
* Copier les infos nécessaires, à savoir la dernière ligne
* La suite dépend de votre outil :
  * ssh sous unix :
    1. Corriger si nécessaire le chemin de la clé privée et utiliser le nom d'utilisateur "ubuntu", soit qq chose de ce genre : `ssh -i toto.pem ubuntu@ec2-46-137-16-33.eu-west-1.compute.amazonaws.com`
    1. Lancer la commande. Suivre les instructions si des erreurs sont signalées.
  * TeraTermPro ou Putty (windows) instructions ici : https://community.vcloudexpress.terremark.com/en-us/product_docs/w/wiki/creating-and-using-ssh-keys.aspx
    1. dans tous les cas, installer Putty pour avoir *pageant*
    1. installer TeraTerm si souhaité
    1. lancer puttygen pour extraire de la paire de clé amazon au format ".pem" la clé privée au format .ppk (note : la clé amazon est celle que l'on trouve dans AWS Management console "key pairs", ce n'est pas celle de votre compte amazon AWS)
    1. ajouter cette clé dans pageant
    * Note : cette clé fait normalement 2048 bits (vu dans pageant)
    1. se connecter avec le nom d'utilisateur "ubuntu" en indiquant d'utiliser pageant
  * Et voilà ! Vous êtes logué sur votre serveur !

Note : on passera ensuite par un load-balancer intermédiaire pour régler le problème des changements de noms/IP mais un load-balancer nécessite un server web sur les machines pour tester qu'elles répondent bien. Or on n'en n'a pas encore...

## Installation avec puppet

### Installation de puppet
le puppet disponible par défaut sous cet ubuntu est bien trop vieux. On va utiliser un backports, comme expliqué ici : http://bitfieldconsulting.com/puppet-tutorial-2

Rien de plus simple : (Le paquet `python-software-properties` est normalement déjà présent.)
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

### Mise à jour et copie de la config puppet
Faire :
```bash
hostname
```
et mettre à jour le fichier "nodes" de puppet avec la config pour cet hôte.

Utiliser ensuite FileZilla ou autre pour copier la config puppet dans le home de notre instance AWS.

### Lancement
```bash
cd ~/puppet
sudo puppet apply --debug --detailed-exitcodes --verbose manifests/site.pp --modulepath=modules --ignorecache --no-usecacheonfailure
```

### Fignolage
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

## Divers

### [[ssmtp]]
voir [[ssmtp]]

### OVH
Rediriger vers une instance AWS :
* mettre une redirection vers www.site.org dans le *.htaccess* à la racine de l'hébergement OVH :
```bash
Redirect permanent / http://www.site.org
```
* créer/modifier le CNAME vers www.site.org pour qu'il pointe sur le load balancer d'AWS

### Restauration d'une sauvegarde EZPZ
Copier l'archive à la racine du home
```bash
sudo unzip site_2011-12-29_10.48pm.zip -d /srv/dev/www/wordpress_instances/site
```
on obtient quelque chose de ce genre :
```bash
Archive:  Lsite_2011-12-29_10.48pm.zip
   creating: /srv/dev/www/wordpress_instances/site/EZPZ_RESTORATION_FILES/
 extracting: /srv/dev/www/wordpress_instances/site/EZPZ_RESTORATION_FILES/site.zip
  inflating: /srv/dev/www/wordpress_instances/site/EZPZ_RESTORATION_FILES/EZPZ_DB.SQL
  inflating: /srv/dev/www/wordpress_instances/site/EZPZ_RESTORATION_FILES/EZPZ_RESTORE.PHP
```
Dans le doute :
```bash
sudo chown -R www-data:www-data /srv/dev/www/wordpress_instances/site/EZPZ_RESTORATION_FILES
```
Puis aller visiter le lien :
```bash
http://www.site.org/EZPZ_RESTORATION_FILES/EZPZ_RESTORE.PHP
```

## Problèmes rencontrés

### Ça ne se connecte pas
* l'IP des instances donnée par ifconfig ou autre n'est pas accessible, c'est normal.
* Les instances changent de nom à chaque redémarrage.
* Le "security group" doit permettre le port demandé
* Le load balancer doit correctement forwarder le port demandé
* Les load-balancer ont une fâcheuse tendance à avoir du mal à replacer une instance en état "up" après un "down". Éditer le test peut aider.