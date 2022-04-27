Site officiel : http://nodejs.org/

Voir aussi [[electron]], [[javascript]], [[npm]], [[express.js]], [[babel]], [[serveur]], [[appli web]], [[API web]], [[base de données]]...


## Introduction
Présentation
* 2009 http://fr.wikipedia.org/wiki/Node.js
* officielle http://nodejs.org/about/
* http://openclassrooms.com/courses/des-applications-ultra-rapides-avec-node-js
* http://30minparjour.la-bnbox.fr/2013/comment-bien-debuter-avec-node-js
* http://www.nodebeginner.org/
* https://github.com/maxogden/art-of-node
* http://fr.openclassrooms.com/informatique/cours/des-applications-ultra-rapides-avec-node-js/construire-son-serveur-http

Références
* http://nodejs.org/api/
* formation https://strongloop.com/node-js/certification/scnd-study-guide/
* http://cdn.dzone.com/sites/all/files/refcardz/rc141-010d-nodejs_2.pdf

blogs
* http://blog.nodejs.org/
* ...

intéressant
* https://engineering.gosquared.com/10-vital-aspects-of-building-a-node-js-application
* 2018 best practices https://serverless.com/blog/common-node8-mistakes-in-lambda/
* 2017 https://github.com/i0natan/nodebestpractices
* https://github.com/LeCoupa/awesome-cheatsheets/blob/master/backend/node.js
* ;-) http://nodejsreactions.tumblr.com/


### Advocacy
* 2018/07 https://serverless.com/blog/2018-serverless-community-survey-huge-growth-usage/
* 2018/06 https://www.thenativeweb.io/blog/2018-06-12-15-47-from-node-to-go-there-and-back-again/
* 2017 https://github.com/maxpert/raspchat/releases/tag/v1.0.0-alpha
* https://www.talentbuddy.co/blog/building-with-node-js-at-netflix/
* http://nerds.airbnb.com/isomorphic-javascript-future-web-apps/
* http://coding.smashingmagazine.com/2013/11/21/introduction-to-full-stack-javascript/
* http://nodeguide.com/convincing_the_boss.html
* where we came from and where we are headed https://medium.com/i-m-h-o/433b55562cd5
* http://www.ebaytechblog.com/2013/05/17/how-we-built-ebays-first-node-js-application
* https://engineering.groupon.com/2013/node-js/geekon-i-tier/
* ~ http://devo.ps/blog/farewell-to-regular-web-development-approaches/
* http://blog.newrelic.com/wp-content/uploads/NewRlic_Nodejs_FINAL.jpg
* https://www.paypal-engineering.com/2013/11/22/node-js-at-paypal/
* http://www.infoworld.com/t/javascript/paypal-and-netflix-cozy-nodejs-237593
* https://speakerdeck.com/ogrange/forum-php-2014-cohabitation-de-php-et-node-dot-js-au-monde-dot-fr-pourquoi-comment

### Controversy
* https://medium.com/code-adventures/farewell-node-js-4ba9e7f3e52b
* à propos du fork https://news.ycombinator.com/item?id=8669557

## Sécurité

### général
* 2019 best practices https://github.com/goldbergyoni/nodebestpractices/blob/master/README.md
* https://nodesecurity.io/
* http://nodesecurity.io/resources
* http://stackabuse.com/securing-your-node-js-app/
* https://blog.codeship.com/node-js-security-tips/
* ssjs injection https://medium.com/@indepthtechio/node-js-server-side-javascript-injection-detection-exploitation-5ec2491f9535
* https://blog.risingstack.com/node-js-security-checklist/


## Langage

### modules

Ancien compatible
```json
	"esnext": "dist/src.es2021/index.js",
	"module": "dist/src.es2021/index.js",
	"main": "dist/src.es2021.cjs/index.js",
	"typings": "dist/src.es2021.cjs/index.d.ts",
	"source": "src/index.ts",
	"sideEffects": false,
```

Moderne compatible
* keep typings to show that the module is typescript compatible:
```json
	"type": "module",
	"module": "dist/src.es2021/index.js",
	"typings": "dist/src.es2021.cjs/index.d.ts",
	"main": "dist/src.es2021.cjs/index.js",
	"source": "src/index.ts",
	"sideEffects": false,
```

Spec: https://nodejs.org/api/packages.html  https://www.typescriptlang.org/docs/handbook/esm-node.html


## Utilisation

### express
Pour express, voir la page dédiée [[express.js]]

### CLI
* https://stackoverflow.com/questions/6398196/detect-if-called-through-require-or-directly-by-command-line
* command line executable: voir [[npm#packagejson]] https://github.com/stereobooster/package.json#bin
  * make executable
  * shebang


### I/O
Read a file
```
const contents = fs.readFileSync('file path', 'utf8')
console.log(contents)
```


### outils
* list https://github.com/lirantal/awesome-nodejs-security
* https://www.npmjs.com/package/nsp

## Installation et mise à jour
http://www.joyent.com/blog/installing-node-and-npm/

### nvm
https://github.com/creationix/nvm
```javascript
curl https://raw.github.com/creationix/nvm/v0.5.0/install.sh | sh
source ~/.nvm/nvm.sh
nvm ls-remote
cat "0.10.26" > .nvmrc
nvm install $(cat .nvmrc)
nvm use
```

### nave.sh
https://github.com/isaacs/nave/
```javascript
 git clone https://github.com/isaacs/nave.git
 cd nave
 pwd
 nave.sh install latest
 nave.sh use latest
```
+ ajouter au path

Mises à jour : ?

### directe
* (non recommandé) https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager,
* direct http://nodejs.org/download/

### cvm
Utiliser cvm bien sûr ^^


## Utilisation

### modules
```javascript
module.exports = <single point>
```
ou
```javascript
exports.<multiple points> = ... "
```
puis
```javascript
require('...')
```


### Invocation
```javascript
node server.js
node server
```
ou même
```javascript
server.js
```
avec ce shebang (cf. http://stackoverflow.com/questions/10696222/how-to-make-javascript-support-shebang et http://unix.stackexchange.com/questions/65235/universal-node-js-shebang)
```javascript
1.!/usr/bin/env node
```

#### Environnement
Convention importante car certains modules lisent ce paramètre et se comportent différemment en fonction.

Vu : lecture de
```javascript
process.env.NODE_ENV
```

Ex.
* express active le cache de templates
* livereload s'active ou pas



### Bonnes pratiques
* https://blog.heroku.com/archives/2014/3/11/node-habits
* ++ http://goldbergyoni.com/checklist-best-practice-of-node-js-in-production/

### Gestion d'erreur
* http://docs.nodejitsu.com/articles/errors/what-are-the-error-conventions
* +++ http://www.joyent.com/developers/node/design/errors notamment *"The usual pattern is that the callback is invoked as callback(err, result), where only one of err and result is non-null, depending on whether the operation succeeded or failed."*
* bonne pratique : encapsuler ses erreurs pendant la propagation http://npmawesome.com/posts/2014-08-11-verror/

Meilleur affichage :
* https://github.com/AndreasMadsen/trace
* https://github.com/AndreasMadsen/clarify

### domaines
* doc officielle http://nodejs.org/api/domain.html
* doc semi officielle sur la gestion d'erreur : http://www.joyent.com/developers/node/design/errors
* https://engineering.gosquared.com/error-handling-using-domains-node-js
* attention http://www.lighthouselogic.com/node-domains-as-a-replacement-for-try-catch/

### require
* pseudo-code : http://nodejs.org/api/modules.html#modules_all_together
* débug : http://stackoverflow.com/questions/21056748/seriously-debugging-node-js-cannot-find-module-xyz-abcd

### callbacks
http://docs.nodejitsu.com/articles/errors/what-are-the-error-conventions

```javascript
var isTrue = function(value, callback) {
  if (value === true) {
    callback(null, "Value was true.");
  }
  else {
    callback(new Error("Value is not true!"));
  }
}
```

### Debug
* croisé windows linux
  * http://www.jetbrains.com/webstorm/webhelp/run-debug-configuration-node-js-remote-debug.html
  * http://delog.wordpress.com/2011/04/08/a-simple-tcp-proxy-in-node-js/

Avec Chrome https://blog.hospodarets.com/nodejs-debugging-in-chrome-devtools

Débug croisé avec Webstorm :
* côté unix (REM : 5858 est le port de débug par défaut de node)
```javascript
node tcpproxy.js 5858 127.0.0.1 8585 &
node --debug-brk=8585 --debug mon_script.js
```
* côté webstorm : lancer un débug node distant standard avec @unix

Debug perfs
* http://techblog.netflix.com/2014/11/nodejs-in-flames.html

### async
* async avec plus de vérifications https://github.com/davepacheco/node-vasync

En cours :
* https://datahero.com/blog/2014/05/22/node-js-preserving-data-across-async-callbacks/
* https://github.com/othiym23/node-continuation-local-storage
* https://www.npmjs.org/package/trace
* https://github.com/TheNodeILs/asynctrace

### REST
* http://www.jorisooms.be/testing-your-node-api-with-supertest/
* auto map to socket.io + pub sub http://net.tutsplus.com/tutorials/javascript-ajax/working-with-data-in-sails-js/
* outil de test ? * https://github.com/typicode/json-server

## frameworks
* http://ocdevel.com/blog/nodejs-frameworks-comparison
* [[express.js]]


## libs

* http://blog.beyondfog.com/websockets-and-more-20-awesome-node-js-npm-modules-we-use-every-day/

### serveur web
* https://www.airpair.com/node.js/posts/nodejs-framework-comparison-express-koa-hapi

### outil ligne de commande
Voir page dédiée [[outil en ligne de commande avec node]]

### système de fichiers
* https://github.com/substack/node-mkdirp

### cluster / parallel
* https://github.com/brianc/node-forky
* job queue : https://github.com/verbling/kickq
* http://strongloop.com/strongblog/whats-new-in-node-js-v0-12-cluster-round-robin-load-balancing/

### config
nconf https://github.com/flatiron/nconf

```javascript
var nconf = require('nconf');
var conf = new nconf.Provider();

conf
   .argv() // read configuration from command line
   .env() // read configuration from environment variables
   .defaults({ // defaults if missing
     'NODE_ENV': 'development'
   });

conf.file('envFile', __dirname + '/config.' + conf.get('NODE_ENV') + '.json');
conf.file(__dirname + '/config.json');
```

### divers
* https://github.com/hackedy/node-xxxtreme
* utile pour emails ? http://nodetoolbox.com/packages/inliner



## production

### architecture (workers, IPC)
* http://goldfirestudios.com/blog/136/Horizontally-Scaling-Node.js-and-WebSockets-with-Redis
* http://stackoverflow.com/questions/6463945/whats-the-most-efficient-node-js-inter-process-communication-library-method


### ops

#### docker
* https://nodesource.com/blog/8-protips-to-start-killing-it-when-dockerizing-node-js/

#### hébergement
http://www.linkedin.com/groups/I-am-planning-deploy-Nodejs-2906459.S.5866031432060649474
* [[Heroku]]
* [[Openshift]]
* DigitalOcean
* platform.sh
* OVH http://pem-musing.blogspot.fr/2014/05/devops-on-ovhs-cloud-with-saltstack.html
* manuel * http://blog.carbonfive.com/2014/06/02/node-js-in-production/

#### déploiement
* shipit
* Deploying Node.js apps without npm using pac http://www.codinginthecrease.com/news_article/show/307636

### Exécution
* En cluster pour perfs et résilience : https://discussion.heroku.com/t/recommended-use-of-nodes-cluster-module/96/2
* http://thenewstack.io/top-four-items-operations-performance-team-know-implementing-node-js/
* https://thomashunter.name/blog/running-a-node-js-process-on-debian-as-a-systemd-service/

#### process management
http://sandinmyjoints.github.io/towards-100-pct-uptime/#/18

foreman
* https://github.com/ddollar/foreman
pm2
* http://devo.ps/blog/2013/06/26/goodbye-node-forever-hello-pm2.html
* https://github.com/Unitech/pm2
* http://www.warpdesign.fr/node-js-production-management-with-pm2/
* http://keymetrics.io/2014/07/02/manage-processes-programmatically-with-pm2/
slc
* https://github.com/strongloop/strong-cluster-control
autres outils
* Forever (dépassé)
* https://github.com/andrewrk/naught (puissant)
* https://github.com/doxout/recluster (+ simple)

### Monitoring
* http://blog.ponyfoo.com/2013/06/27/monitoring-production-grade-node-applications
* http://engineering.spanishdict.com/blog/2013/12/20/the-4-keys-to-100-uptime-with-nodejs
* http://sandinmyjoints.github.io/towards-100-pct-uptime/#/6/3
* https://github.com/arunoda/node-usage

Outil externes
* http://strongloop.com/strongloop-suite/subscription-plans/
* http://blog.newrelic.com/2014/03/13/javascript-error-reporting-ajax-timing-new-relic/
* http://nodetime.com/


### Gestion d'erreur
* http://blog.ponyfoo.com/2013/06/27/monitoring-production-grade-node-applications
* mieux afficher les erreurs : http://massalabs.com/dev/2013/10/17/handling-errors-in-nodejs.html

### logging
* https://npmjs.org/package/log4node
* https://github.com/flatiron/winston

### À trier
* http://www.howtoinstallghost.com/how-to-install-ghost-on-ubuntu-server-12-04/
* http://www.howtoinstallghost.com/how-to-start-ghost-with-forever/
* http://www.howtoinstallghost.com/how-to-start-ghost-as-a-service-on-linux/
* http://www.howtoinstallghost.com/how-to-update-ghost-ami/
* http://www.howtoinstallghost.com/how-to-setup-an-amazon-ec2-instance-to-host-ghost-for-free/
* http://www.howtoinstallghost.com/how-to-host-ghost-on-a-nginx-subdomain/
* http://www.howtoinstallghost.com/how-to-install-ghost-on-heroku/
* http://www.howtoinstallghost.com/how-to-setup-an-amazon-ec2-instance-to-host-ghost-for-free-self-install/
* http://www.howtoinstallghost.com/how-to-use-screen-to-start-ghost/
* http://www.howtoinstallghost.com/how-to-update-ghost/
* http://www.howtoinstallghost.com/configuration-steps-to-perform-after-installing-ghost/
* http://www.howtoinstallghost.com/how-to-install-ghost-on-centos-server-6-4/
* http://www.allaboutghost.com/monitoring-ghost-with-new-relic/
* http://www.allaboutghost.com/script-to-automatically-update-ghost-with-git/
* http://www.allaboutghost.com/example-config-js-sendmail/
* http://www.allaboutghost.com/how-to-add-disqus-comments-to-ghost/
* http://www.allaboutghost.com/how-to-add-facebook-comments-to-ghost/
* http://www.allaboutghost.com/example-config-js-sendgrid/
* http://www.allaboutghost.com/example-config-js-mailgun/
* https://www.digitalocean.com/community/articles/how-to-deploy-node-js-applications-using-systemd-and-nginx
* https://github.com/mafintosh/respawn



## Techniques avancées
* https://jsblog.insiderattack.net/event-loop-and-the-big-picture-nodejs-event-loop-part-1-1cb67a182810
* http://calv.info/an-introduction-to-nodes-new-streams/
* http://www.apcoder.com/2013/10/03/twitter-bot-20-minutes-node-js/
* http://flippinawesome.org/2013/09/30/building-multiplayer-games-with-node-js-and-socket-io/?

### Alternatifs
* http://flippinawesome.org/2014/03/03/jxcore-a-node-js-distribution-with-multi-threading/

### optimisations
* http://dailyjs.com/2014/06/26/optimization-killers/
* Node.js connection pooling http://markdawson.tumblr.com/post/17525116003/node
* http://nodetime.com/ Performance Analytics for Node.js

### interfaçage natif
Voir aussi [[C++]]

https://community.risingstack.com/using-buffers-node-js-c-plus-plus/


### cycle de vie d'une application node

Lancement
1. ...


Sur plus rien à faire :
1. process.exit(0) --> voir process.exit
1. ***-- FIN --***


Sur signal :
1. le signal a-t-il des handlers installés ?
  * **oui** : les handlers sont exécutés
  * **non** : le signal est-il SIGTERM, SIGINT, SIGHUP ou n'importe quel signal avec la disposition Term/Core ?
    * **oui** : sortie immédiate avec code 128 + x ***-- FIN --***
1. le signal est-il SIGUSR1 ?
  * **oui** : lancement du débugueur ***-- FIN --***
1. le signal est-il SIGKILL ou SIGSTOP ? (non overridable, même si handlers)
  * **oui** : sortie immédiate avec code 137 ou 147 ***-- FIN --***
1. l'exécution continue ***-- FIN --***


Sur process.exit() interne
1. émission de l'évènement *process.exit*
1. exécution des handlers *process.on('exit',...* (sont supposés être synchrones !)
1. sortie avec le code indiqué ou 0
1. ***-- FIN --***


Sur process.abort() interne
1. sortie immédiate avec code 134 (= 128 + 6, 6 ~ SIGABRT)
1. ***-- FIN --***


Sur erreur asynchrone
1. y a-t-il des handlers d'uncaught ?
  * **oui** : les handlers sont exécutés
  * **non** : sortie immédiate avec code 8 ***-- FIN --***
1. ***-- FIN --***


(Si child process) sur process.disconnect() http://nodejs.org/api/child_process.html#child_process_child_disconnect
1. sortie normale si plus rien à exécuter
1. ***-- FIN --***


(Si worker) Sur worker.disconnect() http://nodejs.org/api/child_process.html#child_process_child_disconnect
1. close all servers
1. sortie normale si plus rien à exécuter
1. ***-- FIN --***



## outils
Voir aussi [[Javascript#outils]]


### analyse dynamique et traque fuites mémoire
webkit-devtools-agent , voir [[Javascript#analyse_dynamique_et_traque_fuites_mémoire]]

Pour node :
* https://hacks.mozilla.org/2012/11/tracking-down-memory-leaks-in-node-js-a-node-js-holiday-season/

## problèmes rencontrés

### Cannot find module '...'
Grr ! http://stackoverflow.com/questions/21056748/seriously-debugging-node-js-cannot-find-module-xyz-abcd
```javascript
 export NODE_DEBUG=module

### performance
* 2019 - 3 techniques de profilage https://samsaccone.com/posts/why-is-my-webpack-build-slow.html
