Voir aussi [[MySQL]], [[PostgreSQL]], [[SQLite]]...

* https://modern-sql.com/
* https://dev.to/helenanders26/sql-series-from-a-to-z-2pk9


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