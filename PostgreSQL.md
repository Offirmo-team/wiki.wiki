Voir aussi [[base de données]].

## Introduction
https://www.postgresql.org/

Une base de données "couteau suisse". Fonctionalités:
* transactions
* no-sql-like: JSON
  * https://www.postgresql.org/docs/current/functions-json.html
  * https://www.postgresql.org/docs/current/datatype-json.html
* http://rachbelaid.com/postgres-full-text-search-is-good-enough/

Récent:
* 2019 https://modern-sql.com/blog/2019-02/postgresql-11



## Sécurité
http://www.ibm.com/developerworks/library/os-postgresecurity/


## Installation

### cloud
* [[heroku]], inline addon or:
```bash
heroku addons:add heroku-postgresql:dev
heroku pg:promote HEROKU_POSTGRESQL_CHARCOAL_URL
```

### [[Ubuntu]]
```bash
sudo apt-get install postgresql
sudo apt-get install libpq-dev
```

### config
```bash
sudo -u postgres psql
SHOW config_file;
-> /etc/postgresql/9.3/main/postgresql.conf
-> /etc/postgresql/9.3/main/pg_hba.conf
```

### relancer
```bash
sudo /etc/init.d/postgresql restart
```


## Utilisation

### Commun
"Connection string" `postgres://someuser:somepassword@somehost:381/somedatabase`


### Clients graphiques
* officiel https://www.pgadmin.org/
* https://www.jetbrains.com/datagrip/
* all https://wiki.postgresql.org/wiki/PostgreSQL_Clients
  * https://severalnines.com/blog/top-gui-tools-postgresql

## connecteurs

### [[node.js]]
https://medium.com/dailyjs/postgresql-with-nodejs-d0dcedba5884

* **[driver]** "de facto standard" node-postgres https://node-postgres.com/
  * https://github.com/brianc/node-postgres
* Massive JS https://massivejs.org/
  * This is not an ORM, it's a bit more than a query tool https://github.com/robconery/massive-js
  * http://www.craigkerstiens.com/2015/12/08/massive-json/
  * http://www.craigkerstiens.com/2015/11/30/massive-node-postgres-an-overview-and-intro/
  * https://massive-js.readthedocs.io/en/v2/
* ship hold (+ experimental) https://medium.com/dailyjs/postgresql-with-nodejs-d0dcedba5884
* http://rob.conery.io/2015/03/13/bringing-the-power-of-postgres-to-nodejs/
  * et astuces http://rob.conery.io/category/postgres/
* bookshelf / knex
* rdb Object Relational Mapper for postgres https://www.npmjs.org/package/rdb



### Schéma
* https://dba.stackexchange.com/questions/45589/what-are-the-valid-formats-of-a-postgresql-schema-name

### requêtage
Voir aussi [[SQL]]



#### SELECT
```bash
SELECT * FROM users;
```

```bash
SELECT COUNT(*) FROM users;
```

```bash
SELECT
  users.email,
FROM
  users
WHERE
  users.created_at >= date '2014-08-01'
```

#### WHERE
```bash
WHERE
 users.created_at >= date '2014-08-01'
```

```bash
WHERE (metadata->'some_key') IS NULL
AND some_id IS NOT NULL
```

#### ORDER
```bash
ORDER BY
  users.created_at ASC,
  users.last_name ASC;
```


#### Gros exemples
```bash
SELECT
 temp.twitter_export_date,
 temp.facebook_export_date,
 temp.article_id
```
FROM
```bash
 (SELECT DISTINCT ON (article_id)
   twitter_exports.article_id AS article_id,
   twitter_exports.twitter_export_date,
   facebook_exports.facebook_export_date
 FROM
   (SELECT DISTINCT ON (article_id)
     export_tasks.created_at AS twitter_export_date,
     export_tasks.id AS twitter_export_task_id,
     export_targets.content_id AS article_id
   FROM
     export_tasks
   INNER JOIN export_targets
   ON
     export_targets.export_task_id = export_tasks.id
   WHERE
     export_tasks.task = 'articles' AND
     export_tasks.type = 'twitter' AND
     export_tasks.created_at >= timestamp '2015-01-25 10:47:00' AND
     export_tasks.created_at <= timestamp '2015-01-26 10:47:00') AS twitter_exports
 INNER JOIN
   (SELECT DISTINCT ON (article_id)
     export_tasks.created_at AS facebook_export_date,
     export_tasks.id AS facebook_export_task_id,
     export_targets.content_id AS article_id
   FROM
     export_tasks
   INNER JOIN export_targets
   ON
     export_targets.export_task_id = export_tasks.id
   WHERE
     export_tasks.task = 'articles' AND
     export_tasks.type = 'facebook') AS facebook_exports
 ON
   twitter_exports.article_id = facebook_exports.article_id
 ORDER BY
   article_id) AS temp
```
ORDER BY
```bash
 temp.facebook_export_date;
```


#### DELETE
```bash
DELETE FROM table WHERE id=123;
```
http://sql.sh/cours/delete

## Avancé

### NoSQL
* http://www.postgresql.org/docs/9.4/static/datatype-json.html
* http://www.postgresql.org/docs/9.4/static/functions-json.html

```bash
SELECT
  articles.metadata->'foo'->'date' AS date
WHERE
  articles.metadata #>> '{foo,date}' = '2015-01-28'
```

### full text search
http://blog.lostpropertyhq.com/postgres-full-text-search-is-good-enough/


## Problèmes rencontrés
...