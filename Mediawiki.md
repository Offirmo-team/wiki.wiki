MediaWiki est le célèbre moteur de [[wikipédia]].

## Introduction

## Documentation

### Aide sur wikipedia
* "Démarrer avec MediaWiki" (page d'accueil initiale)
  * [http://meta.wikimedia.org/wiki/Aide:Contenu Guide de l’utilisateur]
  * [http://www.mediawiki.org/wiki/Manual:Configuration_settings Liste des paramètres de configuration]
  * [http://www.mediawiki.org/wiki/Manual:FAQ/fr FAQ sur MediaWiki]
  * [https://lists.wikimedia.org/mailman/listinfo/mediawiki-announce Liste de discussion sur les distributions de MediaWiki]

### Syntaxe
* Générale : http://fr.wikipedia.org/wiki/Aide:Sommaire
* Catégories : http://fr.wikipedia.org/wiki/Aide:Cat%C3%A9gorie
* ...

Supprimer le parsing :
```bash
< code >< nowiki >blah blah</ nowiki></ code>
```

Redirection :
```bash
`#REDIRECT [[Page de destination]]`
```

Catégories :
```bash
`[[Catégorie:truc]]`
```
Lien vers une catégorie : un "deux points" devant
```bash
`[[:Catégorie:truc]]`
```

### Administration
* Création d'utilisateur :
  1. se logger en tant qu'admin
  1. special pages -> login/create account
  1. se deconnecter
* Contrôle d'accès : http://www.mediawiki.org/wiki/Preventing_access
* ...

## Installation

### droits d'accès
http://www.mediawiki.org/wiki/Manual:Preventing_access

## Modèles
* http://fr.wikipedia.org/wiki/Aide:Mod%C3%A8le
* http://fr.wikipedia.org/wiki/Cat%C3%A9gorie:Mod%C3%A8le_ajoutant_une_ic%C3%B4ne_de_titre
* un bon modèle box simple et autonome :
```bash
{| class="plainlinks" id="critique" style="border: 1px solid #aaaaaa; background-color: #FFDBDB; margin:1em auto 0.5em auto; padding: .5em;"
|-
|width="1%" valign="middle"|[[link=|Image:Goldenwiki 2.png|40px|alt=]]
| align="center" style="padding-left: 2px" | Cet article est considéré comme critique<br/>Veuillez le modifier avec réflexion.
|}
```

## Serveur mediawiki

### Prérequis
* php
```bash
php -v
```

### Installation
Télécharger mediawiki. Prendre l'adresse de la dernière version ici : http://www.mediawiki.org/wiki/Download
```bash
wget http://download.wikimedia.org/mediawiki/1.17/mediawiki-1.17.0.tar.gz
```
l'extraire dans l'emplacement voulu (attention aux droits) :
```bash
tar xzfv mediawiki-1.17.0.tar.gz
sudo mv mediawiki-1.17.0 /srv/www/mw
sudo chown -R www-data:www-data /srv/www/mw
```
Ensuite, créer un hôte virtuel apache :
```bash
cd /etc/apache2/sites-available
```
avec ce contenu :
```bash
 <VirtualHost *:80>
        ServerAdmin offirmo.net@gmail.com
        ServerName site.com
        DocumentRoot /srv/www/mw
        <Directory /srv/www/mw>
               AllowOverride all
               Options -MultiViews
       </Directory>
</VirtualHost>
```
Puis créer un lien vers ce fichier depuis site-enabled
```bash
cd ../sites-enabled
ln -s ...
```
Redémarrer apache :
```bash
...
```
Accéder à cette adresse :
```bash
...
```

Créer une base de donnée MySQL. Paramètres :
* inter-classements : utf8-bin
Créer un utilisateur avec tous les droits sur cette base (y compris GRANT ?)
* mettre base = localhost sinon NOK (?)
Set-up du wiki :

## Personalisation

### thèmes
* themes http://mediawiki2u.com/

### extensions
* http://paulgu.com/wiki/Home
* http://www.mediawiki.org/wiki/Extension:SyntaxHighlight_GeSHi

## Divers

* http://stackoverflow.com/questions/5935903/how-do-i-add-a-global-template-in-all-mediawiki-pages
* http://www.mediawiki.org/wiki/Help:Magic_words

## perfs
* https://www.mediawiki.org/wiki/Manual:Performance_tuning
* https://www.mediawiki.org/wiki/Manual:Cache
* https://www.mediawiki.org/wiki/User:Ilmari_Karonen/Performance_tuning
* http://techwelkin.com/slow-mediawiki-optimize-to-enhance-performance-part-1
* http://artipc10.vub.ac.be/wordpress/2011/02/18/improving-mediawiki-performance/
* http://dom.as/2007/01/26/mediawiki-performance-tuning/

### sauvegarde de la page d'accueil à l'installation

**MediaWiki a été installé avec succès.**

Consultez le [http://meta.wikimedia.org/wiki/Aide:Contenu Guide de l’utilisateur] pour plus d’informations sur l’utilisation de ce logiciel.

## Démarrer avec MediaWiki
* [http://www.mediawiki.org/wiki/Manual:Configuration_settings Liste des paramètres de configuration]
* [http://www.mediawiki.org/wiki/Manual:FAQ/fr FAQ sur MediaWiki]
* [https://lists.wikimedia.org/mailman/listinfo/mediawiki-announce Liste de discussion sur les distributions de MediaWiki]

[[Category:Outil]]