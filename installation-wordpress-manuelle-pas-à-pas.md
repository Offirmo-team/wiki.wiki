Voir page principale [[wordpress]]

Voir plus bas pour OpenShift 2


## Installation du cœur
* **(wp-cli auto)** accéder à l'application : l'installeur apparaît
* **(wp-cli ok)** le premier compte (on va l'effacer ensuite) : identifiant adminzero mdp adminzero offirmo.net@gmail.com


## basiques
* **(wp-cli ok)** se logguer, faire les mises à jour si nécessaire
* **(wp-cli ok)** créer un deuxième admin, passer dessus
* **(wp-cli ok)** effacer adminzero
* mettre le thème couleur en rouge, pour bien se rappeler qu'on est admin


### ménage
* **(wp-cli ok)** supprimer le plugin hello dolly
* **(wp-cli ok)** supprimer thème Twenty Fourteen

### réglages majeur
dans l'ordre :
* Général
  * **(wp-cli ok)** Membership : par sécurité, désactiver l'inscription d'utilisateurs
  * Timezone : UTC+1
  * **(wp-cli ok)** Date Format : 2015-03-08
  * **(wp-cli ok)** Time Format : 21:17
  * Site language : français
* Écriture
  * ...
* Lecture
  * page d'accueil affiche... (souvent : page)
* Discussion
  * **(wp-cli ok)** par défaut, pas de commentaires (à activer au cas par cas)
  * Autres réglages des commentaires : Un utilisateur doit être enregistré et connecté pour publier des commentaires
  * Avant la publication d’un commentaire : Le commentaire doit être approuvé manuellement
  * **(wp-cli ok)** Avatar par défaut : gravatar
* Medias
  * **(wp-cli ok)** *décocher* Organiser mes fichiers envoyés dans des dossiers mensuels et annuels. Pas si utile et complique analyse / backup.
* Permaliens
  * **(wp-cli ok)** Nom de l’article (c'est toujours mieux, pour la clarté et le SEO)
* activer akismet

### BackupBuddy
BackupBuddy est capital pour à la fois sauvegarder et dupliquer / copier le site. Si l'installation ou le Backup ne fonctionnent pas, inutile d'aller plus loin.
* installer le plugin (manuellement depuis archive)
* saisir les infos de licence (**note : il faut les re-saisir à chaque restauration**)
* configurer :
  * Create a password for restoring or migrating your backups.
  * Where do you want to send your backups (scheduled or manually sent)? : local
  * How often do you want to back up your site? active blogger
  * *sauvegarder*
Un premier backup a alors lieu.
* il doit réussir
* Choisir "envoyer" et créer une destination : mail, "Prestataire technique", +wp_base
* télecharger et stocker importbuddy.php
Modifier plus de paramètres
* Send notification after period of no backups : 7 day
* Limit number of backups to keep by type : 7 full, 14 db, 7 file only (ne doit pas arriver)
* Default base database tables to backup : All tables (including non-WordPress)
Advanced
* Disable language localization
* Logging level : errors and warnings


### Jetpack
Pas si pratique, assez gros. À voir.
* activer : Icône de site
* activer : Monitor
* désactiver : Publier par Email
* désactiver : JSON API
* désactiver : Beautiful Math


## Sécurisation
Installer plugin iThemes Security et commencer la sécurisation :
Global Settings
* Blacklist Lookback Period : 1 day (si accident, éviter de trop embêter l'utilisateur)
* Lockout Period (quelle différence ?) : 720min (12h)
* Enable Email Lockout Notifications
404 detection
* activer
File Change Detection
* File Change Detection : activer
  * Split File Scanning : non
  * ignore list :
```bash
statistiques/
wp-content/uploads/pb_backupbuddy/
wp-content/uploads/pb_backupbuddy/fileoptions/
wp-contenu/uploads/pb_backupbuddy/
wp-contenu/uploads/backupbuddy_backups/
```
Hide login area
* Hide Backend : oui
* Login Slug : connexion
Strong passwords
* Enable strong password enforcement : à partir du niveau "Éditeur"
System tweaks
* tout cocher sauf "Filter Non-English Characters"
Wordpress tweaks
* Remove WordPress Generator Meta Tag
* Remove the Windows Live Writer header.
* Reduce Comment Spam
* ~~Disable login error messages~~ non ! ne sert à rien et donne l'impression que le site est bloqué...
* Disable Extra User Archives : oui
Advanced
* changer les salts
* changer le préfixe des tables
* changer wp-content -> wp-contenu


## Suite : autres réglages

### polylang
* Langues
  * Français fr_FR, ordre : 1
  * English en_US, ordre : 2
* Traduction de phrases
  * (à voir)
* Réglages
  * langue par défaut
  * oui : La langue est déterminée par le contenu
  * oui : Cacher l’information de langue dans l’URL pour la langue par défaut
  * oui : Supprimer /language/ dans les permaliens
  * oui : L'adresse de la page d'accueil contient le code de la langue au lieu du nom de la page
  * non : Activer la gestion des langues et des traductions pour les médias
  * Types de contenu : tout cocher
  * catégories : oui
* Flag Icons
  * coin haut droit
  * [ ] : Make Icons Static or Float.
  * oui : Align Icons Vertically or Horizontically.


## Suite : contenu
* créer les pages d'accueil, bon modèle (Accueil),  correctement liées avec polylang !
  * home - fr
  * home - en
* **(wp-cli ok)** créer les menus
* affecter les menus en-tête / pied + langue
* créer les pages de contact, bon modèle (Contact), idem bien reliées
  * contact - fr
  * contact - en
  * ajouter ces pages à leur menu respectif
* créer les pages darticles, idem bien reliées
  * articles- fr
  * articles- en


## suite : apparence

### options étendard

Apparence -> options étendard
* Général
  * clé de licence
  * éléments à afficher sur la page d'accueil
    * (tout, et à désactiver au cas par cas)
* Apparence
  * Largeur du diaporama : Plein écran
  * Hauteur du diaporama : 270
* Portfolio

Apparence -> Thèmes -> Personnalisation de thème
* Page d'accueil statique
  * La page d’accueil affiche… 	Une page statique


### widgets latéraux
* langue
  * afficher les drapeaux
  * Cacher la langue courante
* recherche
* articles récents

### notes
* WP Dashboard Notes
* Notely ?

### divers
* MiwoFTP

## restauration
Doc officielle https://ithemes.com/codex/page/BackupBuddy

plus quelques migrations à faire manuellement :
* .htaccess
* config
* db polylang _transient_pll_languages_list

## Personalisation pour client
* titre du site
* search and replace sur la sauvegarde
* changer les sels (Ithemes security)
* noter les modifs apportées
* changer le mdp prestataire technique

### Étendard
https://www.themesdefrance.fr/etendard/
* https://www.themesdefrance.fr/documentation/
* modifs de style
* modifs de langue
  * utiliser l'outil Poedit
  * enregistrer puis compiler le .mo

## restauration
Doc officielle https://ithemes.com/codex/page/BackupBuddy


## hébergement
* requirements https://wordpress.org/about/requirements/

### [[OpenShift]]

#### Créer un compte
https://openshift.redhat.com/
* et l'upgrader en bronze ! (gratuit, infos persos)

#### Créer l'app
utiliser cette technique : http://www.mcbsys.com/blog/2015/05/configure-wordpress-on-openshift-without-git-part-1/
* créer un appli PHP 5.4 / MySQL 5.5
* ajouter phpmyadmin comme proposé
* créer une clé
* récupérer les identifiants et utiliser filezilla "SFTP" + "fichier de clé" identifiant + clé privée

### uploader une sauvegarde
Uploader le backup + importbuddy dans `app-root/runtime/repo`


Voir aussi les conseils ici https://disqus.com/home/discussion/openshift-blog/12_tips_for_hosting_wordpress_on_openshift/. https://blog.openshift.com/12-tips-for-hosting-wordpress-on-openshift/

#### Pointer le nom de domaine
* https://help.openshift.com/hc/en-us/articles/202301854-How-can-I-set-up-my-own-domain-name-to-point-to-my-app-

#### Autre méthode non recommandée
* créer un appli wordpress 4 avec mysql et PHP modernes **ATTENTION** structure de fichiers étrange, non sauvegardable
  * nom
  * PHP 5.4 et MySQL 5.5
  * noter les infos de connexion
  * "continue to the application overview"
* ajouter phpmyadmin comme proposé
* aller sur la page de l'appli et finir l'installation de worpress
http://www.hongkiat.com/blog/setup-wordpress-openshift/

### [[OVH]]
* https://www.ovh.com/fr/hosting/guides/g1977.cms_installer_manuellement_wordpress
* https://www.ovh.com/fr/g1375.installer-manuellement-mon-cms


### [[spoon]]
**ATTENTION** même pas fichue de réussir une maj de wordpress !
```bash
spoon run wordpress/wordpress
```

### [[bitnami]]
```bash
https://bitnami.com/stack/wordpress
```

### [[Heroku]]
  * http://stackoverflow.com/questions/22599081/how-to-set-up-wordpress-on-heroku

### [[docker]]
* mysql https://registry.hub.docker.com/_/mysql/
```bash
docker pull mysql
docker run -d --name mysql_test1 -e MYSQL_ROOT_PASSWORD=mysecretpassword -v $(readlink -m mysql):/var/lib/mysql mysql
```
* wordpress (image par défaut, peu pratique)
```bash
docker pull wordpress
docker run --link mysql_test1:mysql --name wordpress_test1 -v /c/Users/:/Users -p 10001:80 -d wordpress
```
* une autre image http://antfie.com/super-easy-dockerised-wordpress/
```bash
docker run --link mysql_test1:mysql --name wordpress_test3 -v /c/Users/:/Users -p 10001:80 -d antfie/wordpress
```

puis http://192.168.59.103:10001
```bash
docker exec -it wordpress_test1 /bin/bash
dpkg-reconfigure dash   <-- répondre no
exit
docker exec -it wordpress_test1 /bin/bash
```
notes
```bash
cd /var/www/html
printf "\nphp_value post_max_size 64M\nphp_value upload_max_filesize 64M\n" >> .htaccess
```

### OVH
hébergement pro pour l'accès ssh ? https://www.ovh.com/fr/hebergement-web/hebergement-pro.xml

## à trier
* créer une connexion logmeTT
```bash
connect 'test-foo.rhcloud.com /ssh /user=54d8b0b05973ca17140000f7 /auth=publickey /keyfile=D:\foo\openshift.ppk'
prompt="]\>"
wait prompt
sendln 'alias ll="ls -la"'
wait prompt
sendln 'cd app-root/data'
```
* se connecter sur la machine openshift avec cette connexion
* installer wp-cli http://wp-cli.org/
```bash
cd /tmp
curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
php wp-cli.phar --info
chmod +x wp-cli.phar
alias wp="/tmp/wp-cli.phar --allow-root"
