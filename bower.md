Voir aussi [[node.js]], [[jspm]], [[webpack]], [[npm]]

## Introduction

Site officiel
* http://bower.io/   https://github.com/bower/bower
* repo : http://sindresorhus.com/bower-components/

Introduction
* http://yeoman.io/packagemanager.html
* http://net.tutsplus.com/tutorials/tools-and-tips/meet-bower-a-package-manager-for-the-web/

* Référence
  * https://github.com/bower/bower

## Installation
Requiert [[node.js]] :
```bash
npm install --global bower
```

## Utilisation

Commandes :

* Install using the dependencies listed in the current directory's bower.json
```bash
bower install
```

```bash
bower update
```

```bash
bower list
```

```bash
bower search bootstrap
bower lookup backbone
bower info toto
```

## Avancé

### .bowerrc
...

### link
https://oncletom.io/2013/live-development-bower-component/

### Création d'un module
Voir aussi [[module web]].
* Créer *bower.json*  http://bower.io/#defining-a-package
```bash
bower init
```
* Déclarer module
```bash
bower register <my-package-name> <git-endpoint>
bower register generic_store.js git://github.com/Offirmo/generic_store.js.git
```
* Badges : http://badge.fury.io/
* versions : utiliserait les tags git ?
```bash
 git tag -a v0.9.1 -m 'version 0.9.1'
```

## problèmes rencontrés
...

## à trier
...