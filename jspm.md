Voir aussi [[javascript]], [[bower]], [[webpack]], [[npm]], [[require.js]]...

http://jspm.io/

## Introduction
Gestionnaire de paquets pour browser. Basé sur SystemJS. Remplace bower+require.js. Possède sa registry avec bibliothèque de shim, et intègre Babel ! **attention, babel ne fonctionne qu'avec chrome**

Références
* http://jspm.io/docs/getting-started.html
* https://github.com/jspm/jspm-cli/wiki/Third-Party-Resources
* SystemJS https://github.com/systemjs/systemjs
  * overview https://github.com/systemjs/systemjs/blob/master/docs/overview.md
  * API https://github.com/systemjs/systemjs/blob/master/docs/system-api.md
  * config API https://github.com/systemjs/systemjs/blob/master/docs/config-api.md

Advocacy
* http://blog.dripstat.com/why-we-switched-from-jspm-to-webpack/
* http://ilikekillnerds.com/2015/07/jspm-vs-webpack/


Counter advocacy
* http://www.nathanblack.org/post/jspm-and-systemjs-high-friction-package-managment


## Utilisation
```
npm install -g jspm
npm install --save-dev jspm
jspm init
jspm install css json text    https://github.com/systemjs/systemjs#plugins
jspm install npm:clean-css --dev         pour build CSS
```
``` bash
jspm install ...
jspm install -y ...
jspm install --dev ...
```

```js
System.import(...)
import './some/style.css!';
import config from './config-service!json';
```
How to shim https://github.com/jspm/jspm-cli/issues/689

### registry
https://github.com/jspm/registry

### bower repo
pas standard https://github.com/2fd/jspm-bower-endpoint
```bash
npm install --save jspm-bower-endpoint
jspm registry create bower jspm-bower-endpoint -y
```

### npm repo
`jspm install npm:lodash-node`

### GitHub


## Problèmes rencontrés

### Github limit
* Chez soi : `jspm registry config github`
  * droits : repo/public_repo
* Travis : https://gist.github.com/topheman/25241e48a1b4f91ec6d4
* n'importe quel autre CI : https://github.com/jspm/jspm-cli/blob/master/docs/registries.md#auto-configuring-registries

