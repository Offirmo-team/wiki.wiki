Une [[base de données]]. Voir aussi [[serveur]], [[appli web]]...


## Introduction

http://redis.io/

*"Redis is an open source, BSD licensed, advanced key-value cache and store. (...) [one of the usage is] if you just need a **feature-rich, networked, in-memory cache**"*

An introduction to Redis data types and abstractions http://redis.io/topics/data-types-intro
* *Redis is not a plain key-value store, actually it is a data structures server, supporting different kind of values*
* keys : *Try to stick with a schema. For instance "object-type:id" can be a nice idea, like in "user:1000". Dots or dashes are often used for multi-words fields, like in "comment:123:reply.to"*

news
* 2019 https://redislabs.com/blog/introduction-redis-gears/


## Utilisation

### redis-cli
```bash
redis-cli
```

### How to ?

#### restart redis
http://support.scalr.net/discussions/questions/2898-how-to-properly-restart-redis-server
* Ubuntu `sudo service redis-server restart` 

#### empty a redis database
http://stackoverflow.com/questions/5756067/how-to-empty-a-redis-database
```bash
redis-cli
  FLUSHDB       - Removes data from your connection's CURRENT database.
  FLUSHALL      - Removes data from ALL databases.
```


## clients

### node
* https://github.com/luin/ioredis
  * https://www.npmtrends.com/ioredis-vs-node-redis


## outils

### accès REST
https://github.com/nicolasff/webdis

### UI
(need to build it)
http://docs.redisdesktop.com/en/latest/install/

```bash
~/work/src/rdm/bin/osx/debug/rdm
```

## problèmes rencontrés
...