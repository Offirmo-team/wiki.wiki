Lib d' [[i18n]] javascript pour client et serveur. Voir aussi [[javascript]], [[node.js]], [[Appli web#lib]]


## Introduction
http://formatjs.io/


## Utilisation côté serveur
Utiliser en priorité une intégration : http://formatjs.io/integrations/

celle avec dust fonctionne bien.
package.json
```javascript
    "dust-intl": "latest",
```
config
```javascript
supported_locales: [ 'en', 'fr' ],
messages = _.zipObject(
  supported_locales,
  supported_locales.map(function(locale) {
    return require('../../../client/i18n/' + locale);
  })
);
```


## Utilisation côté client
Pas encore trouvé de bonne intégration, du coup à la main : http://formatjs.io/github/#core

bower.json


## problèmes rencontrés

### A message must be provided as a String or AST
les infos nécessaires à formatJS ne sont pas envoyées correctement dans les variables du template.