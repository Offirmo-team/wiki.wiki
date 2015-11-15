Voir aussi [[javascript]], [[AngularJS]], [[appli web]]...

## Intro
* Site et doc officiels : http://backbonejs.org/
* bonne doc https://github.com/addyosmani/backbone-fundamentals
* Livre : http://addyosmani.github.io/backbone-fundamentals/

Modules
* http://dhruvaray.github.io/backbone-associations/index.html

Débug
* http://dhruvaray.github.io/spa-eye/

## Utilisation

## Utilisation : Modèles

### création

1. constructor(hash, options)
  1. appelle defaults()
    * peut initialiser des variables et / ou retourner un hash
  1. fusionne hash évt. retourné par *defaults()* (if any) et param hash (si présent) et l'applique
  1. appelle initialize(hash, options)
1. (end of constructor)

```javascript
// Test : simple backbone objects to test Model feature
var App = Backbone.Model.extend({
  constructor: function() {
    console.log("App constructor() called");
    Backbone.Model.apply(this, arguments);
  },
  initialize: function() {
    console.log("App initialize() called");
  },
  defaults: function() {
    console.log("App defaults() called");
    this.set( 'name', "Backbone App 001a" );
  },
  custom: function() {
    console.log("App custom() called on " + this.get('name'));
  }
});

var app1 = new App;
var app2 = new App({name: "Backbone App 002"});

console.log(app1.get('name'));
```

### persistance
* ***sync*** (raw underlying)
* ***fetch*** -> *read*
* ***save*** -> will automatically *update* or *create* depending on presence of model.id
* ***destroy*** -> *delete*
* ***patch***

## Avancé

### héritage
* http://rockycode.com/blog/backbone-inheritance/

* avec mixins http://open.bekk.no/mixins-in-backbone

## Problèmes rencontrés
...

## à trier
* http://blog.pamelafox.org/2013/07/a-guide-to-writing-backbone-apps-at.html
* http://pragmatic-backbone.com/
* http://www.to-string.com/2013/04/20/the-backbonejs-way-of-thinking