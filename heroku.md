Voir aussi [[appli web]], [[serveur]], [[node.js]]...

## Introduction

Tutoriels :
* http://www.mikeball.us/blog/deploying-an-express-app-to-heroku/
* https://devcenter.heroku.com/articles/getting-started-with-nodejs

## Utilisation

### toolbelt
https://toolbelt.heroku.com/debian
```bash
 wget -qO- https://toolbelt.heroku.com/install-ubuntu.sh | sh
```

## node
```bash
 heroku create --region eu
 git push heroku master

 heroku ps
 heroku logs
```
* https://devcenter.heroku.com/articles/node-cluster
* https://discussion.heroku.com/t/recommended-use-of-nodes-cluster-module/96

## Recettes

Données secrètes
* http://stackoverflow.com/questions/7908667/how-to-deploy-heroku-app-with-secret-yaml-configuration-file-without-committing
** https://devcenter.heroku.com/articles/config-vars

Worker
* https://devcenter.heroku.com/articles/asynchronous-web-worker-model-using-rabbitmq-in-node

## Problèmes rencontrés
...

## à trier
http://niel.delarouviere.com/2012/03/the-really-absolute-beginners-guide-to-host-node-js-on-heroku/

outil de lancement : https://github.com/ddollar/foreman

http://blog.getpiggybank.com/npm-private-modules-with-heroku/