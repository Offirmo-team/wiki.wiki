Voir aussi [[mocha]], [[chai]], [[protractor]]...

## Introduction
Sites officiels :
* http://www.webdriver.io/
* https://github.com/camme/webdriverjs + doc http://webdriver.io/docs.html
* Variante adaptée à [[AngularJS]] : https://github.com/webdriverjs/webdriverjs-angular

Bonnes pratiques
* https://gist.github.com/tourdedave/10222309

## Concepts importants
Attention à la distinction :
* élément non présent dans le DOM (se teste avec `element(s)`, `waitFor`)
* élément présent dans le DOM mais non visible (se teste avec `isVisible`)
Beaucoup de commandes comme `click` nécessitent un élément présent **ET** visible (et **attention aux animations !**)


## Utilisation / Intégration
* http://bites.goodeggs.com/open_source/chai-webdriver/


## Recettes

### apprendre xpath
...

### divers
```javascript
console.log('err', err);
console.log('res', res);
```

### naviguer vers une url
```javascript
.url(...)
```

### attendre un chargement
?

### remplir un formulaire
Remplir un champ
```javascript
.setValue('#x', 'A field of 20 chars youhou !!')
.setValue('#complicated-field', ['Back space', 'Delete', 'Foo'])
```
Valider
```javascript
.click('[type=submit]')
```

#### Ajouter du texte à l'existant
```javascript
.addValue('#editor', 'Hello !')
```

### select
accéder et cliquer : http://stackoverflow.com/questions/22153812/with-webdriver-js-how-to-get-the-selected-option-of-a-select

#### accéder
```javascript
.getValue(<selector>, function(err, res) <-- noter que res est une string 0..n
```

#### modifier
* cliquer + défiler :
```javascript
.click('select[name="suggests"]')
.addValue('select[name="suggests"]', ['Down arrow', 'Return'])
```
* sélection directe (1…n)
```javascript
.click('//*[@id="select-id"]/option[1]') // select the 1st option
```
* sélection par contenu
```javascript
 .click('//select[@id="animal-type"]/option[text()="Panda"]')
```

### Vérifier enabled/disabled
??

### récupérer les classes d'un élément
```javascript
.getAttribute('button.undo', 'class', function(err, val) {
  expect(val.split(' ').indexOf('cke_button_disabled')).to.be.above(0);
})
```

### Effectuer un raccourci clavier
```javascript
// Ctrl+C = copy
.keys('Control')
.setValue('#editor', ['c'])
```

Les touches spéciales sont listées ici : https://code.google.com/p/selenium/wiki/JsonWireProtocol#/session/:sessionId/element/:id/value.

Si pas touche spéciale, *.keys('Toto')* insère le texte.

### Appeler une fonction asynchrone (côté test)
```javascript
function partialAction (cb) {
  this.b
    .click('...')
    .click('...', cb);
}

// dans un test
this.b
  ...
  .call(partialAction.bind(this, function(err, value) {
    if (err) return done(err);
  }))
  ...
  .call(done);
```
Note : **il semble d'après test que webdriver attende la fin de l'exécution de partialAction avant de continuer, mais je ne vois pas par quel miracle ???**

### Appeler une fonction dans le navigateur
```javascript
execute
executeAsync
```

### défilement / scroll
http://sqa.stackexchange.com/questions/3499/how-to-scroll-to-bottom-of-page-in-selenium-ide


## Problèmes rencontrés

### type: 'InvalidElementState', message: 'An element command could not be completed because the element is in an invalid state (e.g. attempting to click a disabled element).'
C'est vrai. Mauvais sélecteur.

### Error: done() invoked with non-Error: [object Object]
Vérifier les callbacks ! C'est *(err, val)* et pas *(val)*

### instabilité
Il semble qu'utiliser la machine pendant les tests les perturbe. Les laisser tourner tranquillement.