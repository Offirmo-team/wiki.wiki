Voir aussi [[appli web]], [[serveur]], [[node.js]]...

Site officiel https://www.heroku.com/

## Introduction

Tutoriels :
* http://www.mikeball.us/blog/deploying-an-express-app-to-heroku/

## Installation

### installation du CLI
https://devcenter.heroku.com/articles/heroku-cli#download-and-install

```bash
## npm
npm install -g heroku

## macOs
brew tap heroku/brew && brew install heroku

heroku --version
heroku login

## https://devcenter.heroku.com/articles/heroku-cli#useful-cli-plugins
heroku plugins:install heroku-pg-extras

npm upgrade -g heroku
```

## Utilisation

### node.js

* https://devcenter.heroku.com/articles/getting-started-with-nodejs?singlepage=true
* basique https://devcenter.heroku.com/articles/deploying-nodejs
* détaillé https://devcenter.heroku.com/articles/nodejs-support

config
* package.json engines
* prevent build: heroku postbuild `"heroku-run-build-script": false,` https://devcenter.heroku.com/changelog-items/1557
* env vars


### maintenance
```bash

## list apps
heroku apps

```

### déployer

#### UI
activer auto-deploy

#### CL
Si nécessaire, ajouter le remote :
```bash
heroku git:remote -a html-tests
```
Puis pousser vers le remote heroku :
```bash
git push heroku master
```

## node
https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction
```bash
 heroku create --region eu
 git push heroku master

 heroku ps
 heroku logs
 heroku logs --num 1500
 heroku logs --tail
```
* https://devcenter.heroku.com/articles/node-cluster
* https://discussion.heroku.com/t/recommended-use-of-nodes-cluster-module/96


## []
```bash
heroku pg:info -a 

```


## Recettes

Données secrètes
* monorepo https://medium.com/inato/how-to-setup-heroku-with-yarn-workspaces-d8eac0db0256
* http://stackoverflow.com/questions/7908667/how-to-deploy-heroku-app-with-secret-yaml-configuration-file-without-committing
  * https://devcenter.heroku.com/articles/config-vars
Worker
* https://devcenter.heroku.com/articles/asynchronous-web-worker-model-using-rabbitmq-in-node


## Problèmes rencontrés

### plantages
sur manque de ressources : voir l'ajustement proposé par heroku http://blog.heroku.com/archives/2015/11/10/node-habits-2016#7-avoid-garbage

## à trier
http://niel.delarouviere.com/2012/03/the-really-absolute-beginners-guide-to-host-node-js-on-heroku/

outil de lancement : https://github.com/ddollar/foreman

http://blog.getpiggybank.com/npm-private-modules-with-heroku/