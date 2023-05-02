Techno en pleine évolution.

Voir aussi [[base de données orientée graphe]], [[SQL]], [[NoSQL]], [[ORM]], [[ActiveRecord]]...

* Classements : http://db-engines.com/en/ranking

## Introduction

Classification:
* https://www.allthingsdistributed.com/2018/06/purpose-built-databases-in-aws.html ![databases](https://user-images.githubusercontent.com/603503/43380721-7d0557a6-9415-11e8-87ed-f4851136482f.png)
* https://www.prisma.io/blog/comparison-of-database-models-1iz9u29nwn37


Concepts
* creation, retrieval, update, and deletion (CRUD)
* CAP Theorem : https://en.wikipedia.org/wiki/CAP_theorem
  * Consistency (all nodes see the same data at the same time)
  * Availability (a guarantee that every request receives a response about whether it was successful or failed)
  * Partition tolerance (the system continues to operate despite arbitrary message loss or failure of part of the system)
  * réflexion à ce sujet https://foundationdb.com/key-value-store/white-papers/the-cap-theorem/
* ACID Atomicity, Consistency, Isolation, Durability https://en.wikipedia.org/wiki/ACID
* "big data"
  * http://www.mongodb.com/enterprise-big-data

Types
* Relationelles [[modèle relationnel]]
* Document stores http://off-scale.com/2012/05/nosql-data-versioning/

Réflexion
* 2021 http://squarism.com/2021/07/08/databases-ruin-all-good-ideas/
* https://dzone.com/articles/what-developers-need-to-know-about-databases
* CAP & ACID http://thislongrun.blogspot.fr/2015/03/the-confusing-cap-and-acid-wording.html
* http://blog.confluent.io/2015/03/04/turning-the-database-inside-out-with-apache-samza/


## Bases
* Dgraph https://dgraph.io/
* Spanner https://www.wired.com/2012/11/google-spanner-time/
* [[FaunaDB]]
* [[MySQL]]
* [[PostgreSQL]]
* [[Redis]]
* CouchDB http://couchdb.apache.org/
  * hébergement http://www.iriscouch.com/service
* [[LevelDB]]
* [[MongoDB]]
  * hébergement https://mongolab.com/welcome/
* http://www.rethinkdb.com/
* Hadoop http://hadoop.apache.org/
* Kyoto cabinet/ tycoon  http://hadoop.apache.org/  http://fallabs.com/kyototycoon/
* Riak http://basho.com/riak/
* https://foundationdb.com
* [[elasticsearch]]
* google sheets !
* Dropbox ! http://dailyjs.com/2014/01/23/jellyreader/
* [[firebase]]
* http://blazegraph.com/

## Choix
* 2023 https://www.influxdata.com/blog/how-choose-right-database-2023/
* http://howfuckedismydatabase.com/
* Wikidata https://docs.google.com/a/lemonde.fr/spreadsheets/d/1MXikljoSUVP77w7JKf9EXN40OB-ZkMqT8Y5b2NYVKbU/edit#gid=0
* http://www.sarahmei.com/blog/2013/11/11/why-you-should-never-use-mongodb/
* http://www.rethinkdb.com/blog/mongodb-biased-comparison/
* https://groups.google.com/d/msg/nodejs/1XH1_aQfzGM/O_71l1fAHGQJ
* https://blog.heroku.com/archives/2010/7/20/nosql

## ORM
* http://sequelizejs.com A multi-dialect Object-Relational-Mapper for Node.JS
* multi base ORM https://github.com/1602/jugglingdb
* mongodb http://stackoverflow.com/questions/14732739/node-mongodb-native-or-mongoose


## Outils
* http://bookshelfjs.org/
* http://dailyjs.com/2013/04/15/node-database-library/
* ...