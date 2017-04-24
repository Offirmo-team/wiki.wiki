**mongoDB** est une base de donnée [[noSQL]].

Site officiel : http://www.mongodb.org

## Introduction
Tutoriels :
* http://www.mongodb.org/display/DOCS/Tutorial
* ...

Références :
* Manuel http://docs.mongodb.org/manual/
* BSON http://bsonspec.org/
* Toutes les références http://docs.mongodb.org/manual/reference/
* ...

Advocacy :
* http://blog.mongodb.org/post/49262866911/the-mean-stack-mongodb-expressjs-angularjs-and
* https://blog.serverdensity.com/does-everyone-hate-mongodb/
contre
* http://www.sarahmei.com/blog/2013/11/11/why-you-should-never-use-mongodb/
* http://snmaynard.com/2012/10/17/things-i-wish-i-knew-about-mongodb-a-year-ago/

## Installation
* http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/
* ...

Configuration lives in */etc/mongodb.conf*, databases live in */var/lib/mongodb*, logging goes to */var/log/mongodb/*.log*

## Utilisation

### Clients
* https://robomongo.org/download
* https://github.com/jeromelebel/MongoHub-Mac

### Général
* Data types http://docs.mongodb.org/manual/core/shell-types/
* http://blog.mongolab.com/2013/08/are-you-ready-for-production/

### Production
http://blog.mongolab.com/2013/03/replication-lag-the-facts-of-life/

### Conception
Arbres
* http://seancribbs.com/tech/2009/09/28/modeling-a-tree-in-a-document-database/
* http://docs.mongodb.org/manual/tutorial/model-tree-structures/#data-modeling-trees

### requêtes de recherche


### Ligne de commande
* http://docs.mongodb.org/manual/reference/method/
* http://www.slideshare.net/jwoglamott/mongo-admining

Stopper une commande
```bash
db.currentOp()
db.killOp(...)
```

Requêtage
```bash
db.messages.find({
```
	xdInsertionDate: {
		'$gt':  new ISODate("2013-10-30 19:30:00.000Z"),
		'$lt':  new ISODate("2013-10-30 19:30:00.020Z")
	},
	sSenderCompID: "00120",
	cHead: "D"
```bash
});
```


Création d'une base avec utilisateur :
```bash
use nomrpg_dev
db.addUser("admin", "xxx")
db.addUser("rails", "rrr")
db.system.users.find()
```

Insertion de données
* http://docs.mongodb.org/manual/tutorial/generate-test-data/


à trier
```bash
db.serverStatus()
db.version()
db.stats()
```

```bash
db.collection.find(<criteria>, <projection>)
```

```bash
db.system.namespaces.find()

```

## Utilisation : drivers
https://docs.mongodb.com/ecosystem/drivers/

### Javascript
https://mongodb.github.io/node-mongodb-native/
```bash
yarn add mongodb
yarn add -D @types/mongodb
```

### Java
* http://docs.mongodb.org/ecosystem/tutorial/getting-started-with-java-driver/
* http://api.mongodb.org/java/current/index.html

### ...


## Utilisation avancée

### Transactions
* http://docs.mongodb.org/manual/tutorial/perform-two-phase-commits/

### indexes
* http://docs.mongodb.org/manual/indexes/
* TTL indexes http://docs.mongodb.org/manual/core/index-ttl/

```bash
db.people.ensureIndex( { zipcode: 1}, {background: true, sparse: true } )
```

Obtenir les min/max :
```bash
db.collection.find({},{_id:0, Timestamp:1}).sort({Timestamp:1}).limit(1)[0].Timestamp;
db.collection.find({},{_id:0, Timestamp:1}).sort({Timestamp:-1}).limit(1)[0].Timestamp;
```

### Recherche texte
http://blog.mongohq.com/full-text-search-with-mongodb-and-node-js/?utm_source=nodeweekly&utm_medium=email

### Recherche géo-localisée
TODO

### à trier

* stored functions http://docs.mongodb.org/manual/tutorial/store-javascript-function-on-server/

### Drivers

#### Rails
http://mongoid.org

```bash
class Person
  include Mongoid::Document
  field :first_name, type: String
  field :middle_name, type: String
  field :last_name, type: String
end
```

Below is a list of valid types for fields.
* Array
* BigDecimal (Stores as a String in the database)
* Boolean
* Date
* DateTime
* Float
* Hash
* Integer
* String
* Symbol
* Time

## Administration

### Applis dédiées
robomongo

### Interface HTTP
Il y a une interface intégrée basique, mais pas réussi à l'utiliser : http://www.mongodb.org/display/DOCS/Http+Interface

On va en utiliser de plus puissantes. Tout d'abord, besoin, il faut installer le module mongo pour PHP :
```bash
sudo /usr/local/zend/bin/pecl install mongo
sudo vi /usr/local/zend/etc/conf.d/mongo.ini
```
avec le texte suivant :
```bash
extension=mongo.so
; You may put any extension-specific directives here
```
puis redémarrer apache :
```bash
/etc/init.d/apache2 restart
```
Détails ici : http://www.if-not-true-then-false.com/2010/install-php-mongodb-mongo-driver-on-linux-mac-os-x-windows-unix-bsd/

On peut maintenant installer [[phpMoAdmin]], incroyablement simple : http://www.phpmoadmin.com/

Rock-PHP a l'air bien lui aussi : http://code.google.com/p/rock-php/

## Problèmes rencontrés

### mongo shell asynchrone ?
http://stackoverflow.com/questions/19690146/why-is-mongodb-updating-or-upserting-instead-of-inserting