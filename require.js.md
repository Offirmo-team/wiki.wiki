Voir aussi [[Appli web]]

Site officiel : http://requirejs.org/

## Introduction

Tutos
* intro (fr) http://chez-syl.fr/2012/12/requirejs-api-javascript-du-futur/
* intro un peu + complète (fr) http://www.ringabell.org/un-simple-guide-pour-debuter-avec-requirejs/

Advocacy
* contre, mais incomplet : http://esa-matti.suuronen.org/blog/2013/03/22/journey-from-requirejs-to-browserify/
* contre http://searls.testdouble.com/posts/2013-06-16-unrequired-love.html
* "again with the modules" https://gist.github.com/jrburke/0479f25edfc6bb043ddb

Divers
* http://tech.pro/blog/1561/five-helpful-tips-when-using-requirejs


## Utilisation

Le plus simple
```javascript
define(function() {
  'use strict';

  return {…};
});
```

Ruse pour utilisation dans node :
```javascript
// if node.js : use amdefine (add it with npm)
if (typeof define !== 'function') { var define = require('amdefine')(module); }
```


## plugins
* https://github.com/millermedeiros/requirejs-plugins
  * async : Useful for JSONP and asynchronous dependencies (e.g. Google Maps).
  * font : Load web fonts using the WebFont Loader API (requires propertyParser)
  * goog : Load Google APIs asynchronously (requires async! plugin and propertyParser).
  * image : Load image files as dependencies. Option to "cache bust".
  * json : Load JSON files and parses the result. (Requires text! plugin).
  * mdown : Load Markdown files and parses into HTML. (Requires text! plugin and a markdown converter).
  * noext : Load scripts without appending ".js" extension, useful for dynamic scripts.
* https://github.com/guybedford/require-is (conditional load)
* https://github.com/guybedford/require-css
* https://github.com/guybedford/require-less
* https://github.com/requirejs/text
* dust.js

## Avancé
http://www.insertafter.com//articles-utiliser_requirejs.html

## problèmes rencontrés

### 7s d'attente sans message
* les css! échouent silencieusement
* les css! n'ont pas l'air de prendre en compte baseUrl

### baseUrl n'est pas pris en compte
1. Vu quand on requiert des modules alors que require.js n'a pas encore parsé le require.config. Utiliser la technique main()
1. Vu sur utilisation d'un fichier de config appelé require.js : visiblement conflit avec la lib elle-même !

### Error: Mismatched anonymous define() module
Arrive si on atteint une déclaration de module ordinaire avant que require.js ne soit correctement chargé. Solution : nommer le module ?


## à trier
* angular : http://maxlab.fr/blog/2013/03/angularjs-requirejs-seed/
* http://tech.pro/tutorial/1300/deep-dive-into-requirejs
* http://orizens.com/wp/topics/requirejs-optimizing-and-building-one-file/
* http://www.hiddentao.com/archives/2011/06/23/requirejs-with-progress-indicator/
* http://tech.pro/blog/1561/five-helpful-tips-when-using-requirejs