Le projet apache, ou le célèbre serveur web du [[LAMP]].


## Introduction
Un serveur web historique encore très utilisé.


## Installation
http://doc.ubuntu-fr.org/apache2

### Paquets
Le mieux que j'ai trouvé est d'utiliser le package [[Zend Server]] qui contient apache, PHP, MySQL + interfaces admin

### Manuelle
http://httpd.apache.org/docs/2.2/fr/install.html

```bash
export MAKE=make
./configure --prefix=/xyz/apache2 --enable-module=shared --enable-shared=max --enable-module=rewrite --enable-module=so
make
make install
```

il faut ensuite changer quelques valeurs dans *conf/httpd.conf*
* ... (TODO)

puis lancer le serveur :
```bash
cd /xyz/apache2
bin/apachectl -k start
```


## Utilisation
Par défaut, les fichiers de configuration d'apache sont dans */etc/apache2*

Pour un exemple d'installation de site, voir [[mediawiki]].

Redémarrage :
```bash
sudo /etc/init.d/apache2 restart
```


## Cohabitation avec nginx
http://kbeezie.com/view/apache-with-nginx/

J'affecte tout sur le port 800 :
* /etc/apache2/ports.conf
* /etc/apache2/sites-enabled/*
...


## Avancé

### sous-domaines pour localhost
* http://digitalpbk.blogspot.com/2007/01/making-subdomains-on-localhost.html
  * à compléter par : http://www.cyberciti.biz/faq/httpd-client-denied-by-server-configuration/
* http://httpd.apache.org/docs/2.2/mod/core.html#virtualhost
* XAMPP : http://sawmac.com/xampp/virtualhosts/
```bash
(à ajouter à la fin)
NameVirtualHost *
<VirtualHost *>
   ServerName localhost
   DocumentRoot "F:\xampp\htdocs"
</VirtualHost>
<VirtualHost *>
   ServerName lmpt.localhost
   DocumentRoot "F:\lmpt\lmpt3"
   <Directory "F:\lmpt\lmpt3">
       Order allow,deny
       Allow from all
       Options Indexes FollowSymLinks Includes ExecCGI
       AllowOverride All
       Require all granted
   </Directory>
</VirtualHost>
```

### .htaccess
https://github.com/phanan/htaccess


## Problèmes rencontrés

### Dépannage général
```bash
tail /var/log/syslog
tail /var/log/apache2/access.log
tail /var/log/apache2/error.log -f

ll /etc/apache2/sites-enabled/*
tail /var/log/apache2/xyz.offirmo.net-error_log
tail /var/log/apache2/lmpt.offirmo.net-access_log