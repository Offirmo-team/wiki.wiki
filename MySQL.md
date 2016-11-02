Voir aussi [[SQL]], [[base de données]].

* Site officiel :

## Introduction
doc : http://dev.mysql.com/doc/refman/5.6/en/

http://dev.mysql.com/doc/refman/5.5/en/batch-mode.html

## Installation

### docker (bien !)
...

### locale (mal !)
* vérif si déjà installé (à priori, non)
```bash
rpm -qa | grep -i mysql
```
* download : http://www.mysql.fr/downloads/mysql/#downloads
  * on choisit la version "pure source" pour linux générique, afin de pouvoir choisir l'emplacement d'installation et de se passer des droits admin
* décompression :
```bash
tar xzfv mysql-5.5.16.tar.gz
```
* compilation (cf. le readme, la doc en ligne n'est pas à jour)
```bash
cd mysql-5.5.16
mkdir build-20111004       <-- on fait un build "out-of-tree", bien sûr
cd build-20111004
export MAKE=make
[[cmake]] .. -DCMAKE_INSTALL_PREFIX=/xyz/lamp/mysql
[[ccmake]] .. -> changer l'emplacement d'installation des data
make
make install
```
* post-install (cf. readme
```bash
cd /xyz/lamp/mysql
scripts/mysql_install_db  --datadir=/xyz/lamp/mysqldata
```
* lancement
```bash
bin/mysqld_safe &
```
* petits tests
```bash
bin/mysqladmin version
bin/mysqladmin variables
bin/mysqlshow
```
* vérif que l'on peut relancer le serveur
```bash
bin/mysqladmin -u root shutdown
bin/mysqld_safe &
```
* sécurisation : mise d'un mot de passe :
```bash
bin/mysqladmin -u root password 'abcd'
```
* il faut maintenant ajouter l'option -p lors d'une commande sensible :
```bash
bin/mysqladmin -u root -p shutdown
```



```bash
./bin/mysqladmin -u root -h cmxd7093 password 'new-password'
```

## avancé

### scalabilité
https://github.com/tencent-wechat/phxsql



## Problèmes rencontrés
* http://www.cyberciti.biz/faq/mysql-change-root-password/