Voir aussi [[appli web]], [[serveur]], [[node.js]]...

Site officiel https://www.heroku.com/

## Introduction

Tutoriels :
* http://www.mikeball.us/blog/deploying-an-express-app-to-heroku/
* https://devcenter.heroku.com/articles/getting-started-with-nodejs

## Utilisation

### installation de la « toolbelt »
macOs
```bash
brew tap heroku/brew && brew install heroku
```

https://toolbelt.heroku.com/debian
```bash
 wget -qO- https://toolbelt.heroku.com/install-ubuntu.sh | sh
```

puis `heroku login`

### déployer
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

## Recettes

Données secrètes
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