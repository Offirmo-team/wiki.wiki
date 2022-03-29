Voir aussi [[MySQL]], [[PostgreSQL]], [[SQLite]]...

* https://modern-sql.com/
* https://dev.to/helenanders26/sql-series-from-a-to-z-2pk9


## Introduction
* The SQL murder mystery http://mystery.knightlab.com/


## Securite
https://bobby-tables.com/


## Concepts
* joins
  * cheatsheet https://devhints.io/sql-join
  * https://www.w3schools.com/sql/sql_join.asp
* upsert
* transaction / rollback
* connection pool
* migrations



## Commandes

#### SELECT
```bash
SELECT * FROM users;

SELECT roles FROM users
WHERE id = 1

SELECT * FROM "users__netlify"
WHERE own_id = 'abcd'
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


#### TOSORT

```SQL
SELECT * FROM CITY WHERE CITY.COUNTRYCODE = 'USA' AND CITY.POPULATION > 100000;
SELECT NAME FROM CITY WHERE CITY.COUNTRYCODE = 'USA' AND CITY.POPULATION > 120000;

SELECT CASE attributes['__cohortId']
           WHEN '26253085' THEN 'control'
           WHEN '26342094' THEN 'var1'
           WHEN '26253082' THEN 'var2'
           WHEN '26420550' THEN 'var3'
       END AS cohort,
       event,
       count(event)
FROM raw_product.grow_events
WHERE event LIKE 'grow0.experiment2142.%'
  AND day > '2017-10-16'
  AND attributes['__cohortId'] IN ('26253085', '26342094', '26253082', '26420550')
GROUP BY event, attributes['__cohortId'];
```