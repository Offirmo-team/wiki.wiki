framework pour [[appli web]] par Google. Voir aussi [[javascript]], [[Angular Material]], [[react]], [[famo.us]], [[backbone]], [[serveur]], [[API web]]...

## Introduction
Site officiel : http://angularjs.org/

Documentation :
* guides  http://docs.angularjs.org/guide/
* API ref  http://docs.angularjs.org/api/
* wiki github  https://github.com/angular/angular.js/wiki/_pages
* cheatsheet http://www.cheatography.com/proloser/cheat-sheets/angularjs/
* review https://toddmotto.com/modern-angular-interview-questions

Tutos :
* http://www.thinkful.com/learn/angularjs-tutorial-build-a-gmail-clone/
* Bon http://toddmotto.com/ultimate-guide-to-learning-angular-js-in-one-day/
* http://joelhooks.com/blog/2013/08/03/learn-angularjs-in-a-weekend/
* http://www.thinkster.io/pick/GUIDJbpIie/angularjs-tutorial-learn-to-build-modern-web-apps
* http://dailyjs.com/2013/04/11/angularjs-1/
* avec [[RoR]] : http://www.fullstack.io/edu/angular/rails/

Avancé
* http://ruoyusun.com/2013/05/25/things-i-wish-i-were-told-about-angular-js.html
* http://joelhooks.com/blog/2013/05/22/lessons-learned-kicking-off-an-angularjs-project

Advocacy
* http://fifod.com/an-overview-of-anagularjs-for-managers/
* http://joelhooks.com/blog/2013/09/15/why-i-built-an-angularjs-training-site-on-rails/

Controverse
* http://codeofrob.com/entries/you-have-ruined-javascript.html
* http://okmaya.com/2014/03/12/the-reason-angular-js-will-fail/
* http://lhorie.blogspot.ca/2013/09/things-that-suck-in-angularjs.html
* http://angularlight.org/

Divers :
* http://cheatography.com/proloser/cheat-sheets/angularjs/

Exemples
* https://github.com/maxdow/angularjs-requirejs-seed
* https://github.com/elsom25/angular-requirejs-html5boilerplate-seed
* http://scotch.io/tutorials/javascript/angularjs-multi-step-form-using-ui-router

### Concepts
* +++ Difference between Service, Factory and Provider in AngularJS https://gist.github.com/Mithrandir0x/3639232
scopes
* http://blog.carbonfive.com/2014/02/11/angularjs-scopes-an-introduction/
directives

### Bonnes pratiques
* http://blog.angularjs.org/2014/02/an-angularjs-style-guide-and-best.html
* http://engineering.nulogy.com/posts/code-organization-in-angular/
* simplification http://toddmotto.com/rethinking-angular-js-controllers/
* https://github.com/angular/angular.js/wiki/Anti-Patterns
* http://www.jacopretorius.net/2013/07/angularjs-best-practices.html

### Angular 2.0
* site officiel https://angular.io/
* https://docs.google.com/presentation/d/1XQP0_NTzCUcFweauLlkZpbbhNVYbYy156oD--KLmXsk/preview?sle=true&slide=id.p
* http://eisenbergeffect.bluespire.com/all-about-angular-2-0/
* http://victorsavkin.com/post/118372404541/the-core-concepts-of-angular-2
* http://developer.telerik.com/featured/will-angular-2-be-a-success-you-bet/
* http://orizens.com/wp/topics/5-steps-to-prepare-your-angular-1-code-to-angular-2/
* 


## Sécurité
* Avec [[express.js]] : http://www.mircozeiss.com/using-csrf-with-express-and-angular/


## Conception et organisation
* Google's Angular Best Practice for App Structure https://docs.google.com/a/lemonde.fr/document/d/1XXMvReO8-Awi1EZXAXS4PzDzdNvV6pGcuaF4Q9821Es/pub
* Google's AngularJS Style Guide https://google-styleguide.googlecode.com/svn/trunk/angularjs-google-style.html
* REM Google JavaScript Style Guide http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml
* https://medium.com/@bluepnume/sane-scalable-angular-apps-are-tricky-but-not-impossible-lessons-learned-from-paypal-checkout-c5320558d4ef#.naosrr376
* https://medium.com/@bojzi/anatomy-of-a-large-angular-application-f098e5e36994#.hs6u6npnl


## Utilisation

### interfaçage avec du code non-angular
depuis angular :
```javascript
function toBeCalled() { $scope.$apply(function...); }
```

### Loader et démarrage manuel
* utiliser AngularAMD.bootstrap http://marcoslin.github.io/angularAMD/#/home
* bootstrap http://docs.angularjs.org/guide/bootstrap
* + anti flicker http://docs.angularjs.org/tutorial/step_03  http://docs.angularjs.org/api/ng.directive:ngBind
* exemple http://plnkr.co/edit/UowJpWYc1UDryLLlC3Be?p=preview

### $scope
http://modernweb.com/2014/07/14/leverage-scope-creep-depth-tutorial-angular-js-scope/

```javascript
scope.$on('$destroy', function() {
  // do some cleaning stuff
});
```

### ng-repeat
https://docs.angularjs.org/api/ng/directive/ngRepeat

Special properties are exposed on the local scope of each template instance, including:
```javascript
Variable  Type     Details
$index    number   iterator offset of the repeated element (0..length-1)
$first    boolean  true if the repeated element is first in the iterator.
$middle   boolean  true if the repeated element is between the first and last in the iterator.
$last     boolean  true if the repeated element is last in the iterator.
$even     boolean  true if the iterator position $index is even (otherwise false).
$odd      boolean  true if the iterator position $index is odd (otherwise false).
```

*The expression should be in the form 'item in collection[ track by id]'.*
```javascript
ng-repeat="item in items"
ng-repeat="elem in articles | orderBy:'updatedAt':true"
ng-repeat="value in [4, 4] track by $index" https://docs.angularjs.org/error/ngRepeat/dupes
ng-repeat="user in users"
ng-repeat="(id, user) in userMap" https://docs.angularjs.org/error/ngRepeat/iidexp
ng-repeat="artMedia in (article.resources.medias | articleMediaUsed:article.resources:true | filter:{type: 'article'})"
ng-repeat="item in cart | filter:{ type: ['image'] }"
```

```javascript
header ng-repeat-start="item in items">...
div class="body">Body {{ item }}
footer ng-repeat-end>...
```

#### filtres
```javascript
orderBy:'name'
...
```

### ng-class
* "How to use conditional in ng-class" http://stackoverflow.com/questions/15397252/angularjs-toggle-class-using-ng-class
* et aussi http://scotch.io/tutorials/javascript/the-many-ways-to-use-ngclass

```javascript
<i ng-class="foo-class"
<i ng-class="a_scope_var"
<i ng-class="[styleOne, styleTwo]"
<i ng-class="{'icon-autoscroll': autoScroll, 'icon-autoscroll-disabled': !autoScroll}"
<i ng-class="{true: 'icon-autoscroll', false: 'icon-autoscroll-disabled'}[autoScroll]"
<i ng-class="autoScroll ? 'icon-autoscroll' : 'icon-autoscroll-disabled'"
<i ng-class="$even ? 'even-row' : 'odd-row'"  <-- in a ng-repeat
$first, $last, $even, $odd
```

### ng-hide / ng-show / ng-if
http://scotch.io/tutorials/javascript/how-to-use-ngshow-and-nghide

```javascript
<div ng-show="!isEven(myNumber)"
```

Penser à utiliser ng-src pour les img !

```javascript
<img ng-src="http://i.imgur.com/vkW3Lhe.jpg" ng-show="aminal == 'cat'"
```

Et penser à utiliser ng-if, pour optimiser la charge Angular. Attention aux inits si des éléments ne sont pas dans le DOM au début.

```javascript
<div ng-if="opened"
```

### ng-switch
https://docs.angularjs.org/api/ng/directive/ngSwitch

Préférer ng-if si moins de 3 éléments.

```javascript
<ANY ng-switch="expression">
  <ANY ng-switch-when="matchValue1">...</ANY>
  <ANY ng-switch-when="matchValue2">...</ANY>
  <ANY ng-switch-default ng-init="reportUnknownNodeType()">...</ANY>
</ANY>
```

### modules & Dependency injection

#### modules
* https://docs.angularjs.org/guide/module
* https://docs.angularjs.org/api/ng/function/angular.module
* configure https://docs.angularjs.org/api/ng/type/angular.Module#configure
* run https://docs.angularjs.org/api/ng/type/angular.Module#run

##### alternative
* https://github.com/olov/ng-annotate
* un module global :
```javascript
var global_module_instance;
Object.defineProperty(window, 'global_ng_module', {
	enumerable: true, // why not ?
	set: function() {
		throw new Error('You can’t assign window.global_module !');
	},
	get: function() {
		if(global_module_instance) return global_module_instance; // already OK
		global_module_instance = angular.module('global_ng_module', [
			'ui.bootstrap'
		]);
		return global_module_instance;
	}
});
```

#### DI
* http://docs.angularjs.org/guide/di
* Bonne explication http://toddmotto.com/angular-js-dependency-injection-annotation-process/
* https://github.com/angular/angular.js/wiki/Understanding-Dependency-Injection

Utiliser un seul module ?

Simplifier la DI mais pouvoir quand-même minifier :
* https://github.com/olov/ng-annotate
* https://github.com/mzgol/grunt-ng-annotate
* https://github.com/yeoman/grunt-usemin

### directives
* "creating custom directives" http://docs.angularjs.org/guide/directive
* API http://docs.angularjs.org/api/ng/service/$compile
* Conventions https://github.com/mgechev/angularjs-style-guide#directives
* bon guide http://www.sitepoint.com/practical-guide-angularjs-directives/ + suite
* fonctionnement interne http://odetocode.com/blogs/scott/archive/2014/05/28/compile-pre-and-post-linking-in-angularjs.aspx
* À noter l'ordre d'exécution est **contrôleur** --> **DOM rendering** -> **link**. Si des variables de scope sont nécessaires au rendering, les initialiser dans le contrôleur !
```javascript
.directive('theDirective', function() {
  return {
               restrict: 'EACM',  (E = element, A = attribute)
    [optional] scope: true   //< new scope prototipically inheriting from parent properties
     [ou bien] scope: {          //< isolate scope with the following properties :
                 foo: '@bar',  // (string)  <the-directive bar="hello {{name}} !"
                 foo: '=?bar', // (var)  <the-directive bar="parentBar"
                 foo: '&bar'   // (expr) <the-directive bar="count = count + value"
               },
    [optional] transclude: true, // on peut réutiliser du contenu avec <transclude>
               template: '<div>...',
               templateUrl: 'my-dialog.html', // XXX attention si usage de ça, la template est chargée en asynchrone et link n'est plus fiable !!
    <strike>[optional] replace: true, // to completely replace element</strike> XXX deprecated
    [optional] controller: 'XyzController',
    [optional] require: 'AbcController' || ['AbcController', 'DefController'],  // utilisé pour parler entre directives sur le même élément, ou pas (^ etc. complexes)
    [optional] link: function link(scope, iElement, iAttrs, controller, transcludeFn, {required controlers}) {
  };
})
.controller('XyzController', [
  '$scope',
  '$element',
  '$attrs',
  '$transclude',
  '$rootScope',
  '$window',
  '$q',
  ...,
  function($scope, $element, $attrs, $transclude) { ... }
]);;
```

#### Doc : directive declaration style
restrict : String of subset of 'EACM' which restricts the directive to a specific directive declaration style. If omitted, the default (attributes only) is used.
```javascript
E - Element name: <pre><my-directive></my-directive></pre>
A - Attribute (default): <pre><div my-directive="exp"></div></pre>
C - Class: <pre><div class="my-directive: exp;"></div></pre>
M - Comment: <pre><!-- directive: my-directive exp --></pre> ***(deprécié)***
```

#### Doc : Scope binding
https://docs.angularjs.org/api/ng/service/$compile

scope :
* If set to ***true***, then a new scope will be created for this directive. If multiple directives on the same element request a new scope, only one new scope is created...
```javascript
scope: true;
```
* If set to ***{} (object hash)***, then a new "isolate" scope is created. The 'isolate' scope differs from normal scope in that it does not prototypically inherit from the parent scope.
```javascript
scope: {
  customerInfo: '=info'
},
```

The 'isolate' scope takes an object hash which defines a set of local scope properties derived from the parent scope :
* ***@ or @attr*** - bind a local scope property to the value of DOM attribute. The result is always a string since DOM attributes are strings. If no attr name is specified then the attribute name is assumed to be the same as the local name. Given <widget my-attr="hello {{name}}"> and widget definition of scope: { localName:'@myAttr' }, then widget scope property localName will reflect the interpolated value of hello {{name}}. As the name attribute changes so will the localName property on the widget scope. The name is read from the parent scope (not component scope).
* ***= or =attr*** - set up bi-directional binding between a local scope property and the parent scope property of name defined via the value of the attr attribute. If no attr name is specified then the attribute name is assumed to be the same as the local name. Given <widget my-attr="parentModel"> and widget definition of scope: { localModel:'=myAttr' }, then widget scope property localModel will reflect the value of parentModel on the parent scope. Any changes to parentModel will be reflected in localModel and any changes in localModel will reflect in parentModel. If the parent scope property doesn't exist, it will throw a NON_ASSIGNABLE_MODEL_EXPRESSION exception. You can avoid this behavior using =? or =?attr in order to flag the property as optional.
* ***& or &attr*** - provides a way to execute an expression in the context of the parent scope. If no attr name is specified then the attribute name is assumed to be the same as the local name. Given <widget my-attr="count = count + value"> and widget definition of scope: { localFn:'&myAttr' }, then isolate scope property localFn will point to a function wrapper for the count = count + value expression. Often it's desirable to pass data from the isolated scope via an expression and to the parent scope, this can be done by passing a map of local variable names and values into the expression wrapper fn. For example, if the expression is increment(amount) then we can specify the amount value by calling the localFn as localFn({amount: 22}).

#### Doc : transclude
Après essai, le code semble evalué dans le scope du parent.

```javascript
<div>
  ...
  <div ng-transclude><«div>
  ...
</div
```

#### Code
```javascript
<div ng-app="myApp" template-field></div>
```

```javascript
angular.module('myApp', [])
.directive('templateField', function () {
  return {
    restrict: 'A',
    template:'<input type="text" value="{{field}}" ng-repeat="field in [\'title\',\'body\']" />'
    replace: true,
    controller: 'XyzCtrl',
    link: function link(scope, element, attrs) {
      ...
    }
  };
});
```
* note : le contrôleur est créé avant le link()
* Au passage : http://stackoverflow.com/questions/15344306/angularjs-ng-repeat-in-combination-with-custom-directive

#### directive filtre
http://stackoverflow.com/questions/11616636/how-to-do-two-way-filtering-in-angular-js

### $resource
* https://code.angularjs.org/1.3.0/docs/api/ngResource/service/$resource

#### Déclaration d'une ressource

```javascript
var User = $resource('/user/:userId', {userId:'@id'});
```

#### Utilisation d'une ressource

```javascript
var user = User.get({userId:123}, function() {
  user.abc = true;
  user.$save();
});
```


### $watch
https://www.accelebrate.com/blog/effective-strategies-avoiding-watches-angularjs/

```javascript
var watchExpression = 'article.resources.medias | articleMediaUsed:article.resources:true';
scope.$watchCollection(watchExpression, function () {
```

#### one time binding
https://docs.angularjs.org/guide/expression#one-time-binding

### Formulaires
* https://docs.angularjs.org/guide/forms
* http://dailyjs.com/2013/06/06/angularjs-7/
* voir aussi [[html]]

NOTE the $parent.someForm : form have their own controlers, this allows the parent (if needed) to access it cf. http://stackoverflow.com/a/23943259/587407
```javascript
<form role="form" name="$parent.someForm" ng-submit="submit()">
```

Exemple (note : avec bootstrap, dans une modale)
```javascript
<form role="form" name="myForm">

  <div class="modal-header">
    <button type="button" class="close" data-dismiss="modal" aria-hidden="true">&times;</button>
    <h4 class="modal-title">Un beau formulaire</h4>
  </div>

  <div class="modal-body">

    <div class="form-group"
    ng-class="{ 'has-error': myForm.publication.$invalid }">
      <label class="control-label" for="publication">Publication</label>
      <select class="form-control" required
      name="publication"
      ng-model="publication"
      ng-options="o.label for o in publications"></select>
    </div>

    <div class="form-group" ng-class="{ 'has-error': myForm.editionDate.$invalid }">
      <label class="control-label" for="editionDate">Date d’édition</label>
      <input bootstrap-datepicker required type="text" class="form-control"
      name="editionDate"
      placeholder="JJ/MM/AAAA"
      ng-model="editionDate"
      date-format="ISOString" />
    </div>

  </div>

  <div class="modal-footer">
    <button type="button" class="btn btn-default" data-dismiss="modal">Fermer</button>
    <button type="submit" class="btn btn-primary"
    ng-disabled="myForm.$invalid"
    ng-click="doStuff()">Exporter</button>
  </div>

</form>
```

### déclaration
```javascript
class="foo bar"
ng-class="{ highlight: authorHighlight.PivotId === author.PivotId }"
ng-class="['article-media-node', 'media-node-image']"
ng-class="['grid-alpha', *, 'grid-omega'][$index % 3]">
```


## Debug

### dans le navigateur
* inspection : Si Angular est en mode débug (cf. https://docs.angularjs.org/guide/production), on peut regarder les classes ng-binding, ng-scope, ng-isolated-scope...
* inspecter/manipuler le scope d'un élément :
```javascript
angular.element($0).scope()
angular.element($0).scope().$apply('scopeProperty = "foo"')
```

### plugins (chrome)
* bof batarang https://github.com/angular/angularjs-batarang

### IDE
* webstorm http://www.basarat.com/2013/07/debugging-angularjs-source-with-webstorm.html

## Avancé

### routage
* http://stackoverflow.com/questions/21023763/difference-between-angular-route-and-angular-ui-router
* intégré https://docs.angularjs.org/api/ngRoute
* mieux : ui-router

Activer le mode HTML5 (mieux, mais nécessite d'être supporté par le serveur)
```javascript
var app = angular.module('App', ['ui.router', 'ui.bootstrap']);

app.config(function($locationProvider) {
  $locationProvider.html5Mode(true);
  ...
```

#### ui-router
https://github.com/angular-ui/ui-router *"States are bound to named, nested and parallel views, allowing you to powerfully manage your application's interface."*

* présentation http://slides.com/timkindberg/ui-router#/
* Ne pas utiliser $location
* À lire dans l'ordre
  * https://github.com/angular-ui/ui-router/wiki
* astuces http://scotch.io/tutorials/javascript/3-simple-tips-for-using-ui-router
* FAQ https://github.com/angular-ui/ui-router/wiki/Frequently-Asked-Questions
* script loader https://github.com/angular-ui/ui-router/issues/479#issuecomment-26232775

```html
<body>
   <div ui-view></div>
   <!-- We'll also add some navigation: -->
   <a ui-sref="state1">State 1</a>
   <a ui-sref="state2">State 2</a>
</body>
```

```javascript
// in app-states.js (or whatever you want to name it)
$stateProvider.state('contacts', {
  template: '<h1>My Contacts</h1>'
})
```

```javascript
$state.go(state, params, options)
$state.go('articleError.private', {id: $scope.article.id}, {location: 'replace'});
```

#### ui-router-extras
Extension de ui-router, fonctionne avec AngularAMD pour offrir du lazy-loading https://github.com/christopherthielen/ui-router-extras

#### sur erreur de routage
http://stackoverflow.com/questions/15672154/how-can-i-redirect-to-a-404-when-a-promise-is-rejected-in-route-config-angular
```javascript
$scope.$on('$routeChangeError', function(arg1, arg2, arg3, arg4){
  if(arg4.status == 404) {
    $location.url('/my-error-route');
  }
});
```
en complément de ui-router ?
```javascript
$urlRouterProvider.otherwise("/404");
```


### i18n
* https://scotch.io/tutorials/internationalization-of-angularjs-applications
* angular gettext http://angular-gettext.rocketeer.be/

### vitesse / optimisation
* http://www.aaron-gray.com/delaying-the-digest-cycle-in-angularjs/
* http://www.binpress.com/tutorial/speeding-up-angular-js-with-simple-optimizations/135
* (un peu dépassé) http://www.binpress.com/tutorial/speeding-up-angular-js-with-simple-optimizations/135

### ng-href
http://scotch.io/tutorials/javascript/use-angularjs-and-nghref-to-grab-css-dynamically

### filtrage 2-way binding
Voir http://devdocs.io/angular/ng/type/ngmodel.ngmodelcontroller

```javascript
directive('removeHtmlEntities', ['formatters', function(formatters) {
  return {
    restrict: 'A',
    require: 'ngModel',
    link: function(scope, element, attr, ngModel) {

      // DOM -> parsers -> model
      ngModel.$parsers.push(function (domValue) {
        return domValue;
      });

      // model -> $formatters -> DOM
      ngModel.$$formatters.push(function (modelValue) {
        return modelValue;
      });

    }
  };
}])
```

Note sur l'ordre :
```javascript
<div ckeditor ng-model="text"
 filter-forbidden-chars
 strip-tags
 trim-whitespaces
></div>
```
* Les *$parsers* seront exécutés dans l'ordre **ANTI-ALPHABÉTIQUE** (pipeline) :
  1. trim-whitespaces ->
  1. strip-tags ->
  1. filter-forbidden-chars ->
  1. (ceux ajoutés en interne dans la directive ckeditor avec ".push")
* Les *$formatters* seront appelés dans l'ordre **INVERSE** (pipeline inverse)

### one-time binding
en détail http://toddmotto.com/angular-one-time-binding-syntax/

### utiliser un filtre programmatiquement
C'est possible : https://code.angularjs.org/1.3.2/docs/guide/filter

### chaîne de $destroy
* http://www.bennadel.com/blog/2706-always-trigger-the-destroy-event-before-removing-elements-in-angularjs-directives.htm
* http://www.bennadel.com/blog/2548-don-t-forget-to-cancel-timeout-timers-in-your-destroy-events-in-angularjs.htm

### Validation
http://blog.thoughtram.io/angularjs/2015/01/11/exploring-angular-1.3-validators-pipeline.html

## Tests unitaires
Voir aussi [[mocha]], [[chai]]
* exemples divers https://github.com/daniellmb/angular-test-patterns
* http://docs.angularjs.org/guide/dev_guide.unit-testing
* http://www.yearofmoo.com/2013/01/full-spectrum-testing-with-angularjs-and-karma.html
* http://www.yearofmoo.com/2013/09/advanced-testing-and-debugging-in-angularjs.html
* ++ ***Exemple concret de tests DOM*** : https://github.com/vojtajina/ng-directive-testing/blob/start/test/tabsSpec.js

### runner
...

### scopes
Bien tester avec un child scope quand il le faut :

```javascript
describe('foo', function () {
  var parentScope, childScope;

  beforeEach(inject(function ($injector) {
    $rootScope = $injector.get('$rootScope');
    parentScope = $rootScope.$new();
    childScope = parentScope.$new();
```
Puis pour un élément complet
```javascript
    var $compile = $injector.get('$compile');
    element = $compile(...)(childScope);
```
ou pour une directive (isolateScope)
```javascript
    var $compile = $injector.get('$compile');
    element = $compile('<div ma-template></div>')(parentScope);
    childScope = element.isolateScope();
    parentScope.$digest();
```
ou pour un contrôleur seul (non recommandé)
```javascript
    var $controller = $injector.get('$controller');
    $controller('SearchImagesCtrl', {
      $scope: childScope
    });
```

### moquer des modules

Tout d'abord, a-t-on vraiment besoin de moquer le module ? Ex. :
```javascript
describe('...', function () {
  var $log;

  beforeEach(inject(function ($injector) {
    $log = $injector.get('$log');
    sinon.stub($log, 'error');
  });

  afterEach(function () {
    $log.error.restore();
  });

  ...
  expect($log.error).to.not.have.been.called;
```

S'il faut vraiment mocker tout le module, alors cf. http://stackoverflow.com/questions/14238490/angularjs-unit-tests-injecting-dependent-services

L'injection de dépendances AngularJS fonctionne en mode "dernier déclaré prend la main" donc :

```javascript
beforeEach(module('module.under.test'));

beforeEach(function() {
  // mock depended service
  spy = sinon.spy();
  angular.module('mocked.module', [])
  .service('mockedService', function () {
    return {
      doStuff: spy
    };
  });
});
```
ou mieux
```javascript
beforeEach(module('module.under.test'));

// Put a spy on export service
beforeEach(function () {
  spy = sinon.spy();
  angular.module('module.under.test')
  .config(['$provide', function ($provide) {
    $provide.decorator('mockedService', function () {
      return {
        doStuff: spy
      };
    });
  }]);
});
```

### requêtes réseau
Avant
```javascript
$httpBackend = $injector.get('$httpBackend');
$httpBackend
  .whenGET('/api/foo?articleId=1&limit=30&offset=0')
  .respond(200, [{...}, {...}]);
$httpBackend.whenGET('/api/sections').respond(400); // <-- NOK
```

Pendant
```javascript
...
$httpBackend.flush();
scope.$digest();
```
Après
```javascript
afterEach(function () {
  $httpBackend.verifyNoOutstandingExpectation();
  $httpBackend.verifyNoOutstandingRequest();
});
```

Double avant / attente
```javascript
$httpBackend.whenPUT('/api/foo').respond(200);
$httpBackend.expectPUT('/api/foo', expected).respond(200);
$timeout.flush();  <-- triggers stuff
```

Réponse maline
```javascript
$httpBackend.whenPATCH('/api/foo/1').respond(function (data) {
  return [200, data];
});
```

### timers
```javascript
$timeout.flush(30000 * 11);
```


### DOM

#### Instanciation
Si directive :
```javascript
var createElement, element, parentScope, directiveScope;

beforeEach(inject(function($injector) {
  var $compile = $injector.get('$compile');
  var $rootScope = $injector.get('$rootScope'),

  parentScope = $rootScope.$new();
  parentScope.paramXyz = ...  <-- prepare scope

  createElement = function () {
    element = $compile('<a my-directive xyz="paramXyz"></a>')(parentScope);
    directiveScope = element.isolateScope();
    parentScope.$digest();
    $httpBackend.flush(); <-- if needed
  };
}));
```

tests :

```javascript
it('should do XYZ', function() {
  parentScope.xyz = ...    <-- optionnal : adjust scope
  createElement();

  expect(...
});
```


Si HTML brut :
```javascript
var tpl = require('text!modules/routes/admin/permissions/index.html');

var createElement, element, parentScope, childScope;

beforeEach(inject(function($injector) {
  var $controller = $injector.get('$controller');
  var $compile = $injector.get('$compile');
  var $rootScope = $injector.get('$rootScope'),

  parentScope = $rootScope.$new();
  childScope = parentScope.$new();

  createElement = function () {
    $controller('CorrespondingControler', {$scope: childScope});
    element = $compile(tpl)(childScope);
    parentScope.$digest();
    $httpBackend.flush(); <-- if needed
  };
```

#### Test
Utiliser https://github.com/chaijs/chai-jquery

##### Test de l'état
https://docs.angularjs.org/api/ng/function/angular.element

```javascript
beforeEach(function() {
  submitButton = element.find('button[type="submit"]');
  myInput = element.find('select[name="myInput"]');
});
```

```javascript
expect(element.find('#content')).to.contain('blah blah');
```

Formulaires :
* input
```javascript
expect(myInput.val()).to.equal(...) ou to.have.value ??
```
* bouton
```javascript
expect( button ).to.have.value('Valider');  //< et pas to.contain ou to.have.text
expect(submitButton).to.be.disabled;
```
* select
```javascript
selectInput = element.find('select');
expect( selectInput.find('option:selected')).to.have.text('foo');
expect( $(selectInput.find('option')[2]) ).to.have.text('bar');
```
* checkbox
```javascript
expect( input.prop('checked') ).to.be.ok;
expect( input.prop('checked') ).not.to.be.ok;
```
* validité globale
```javascript
expect(childScope.myForm.myInput.$invalid).to.be.true;
```

Visibilité (spécial angular)
```javascript
expect(sectionInput.parent()).to.have.class('ng-hide');
```


##### Stimulation
clic
```javascript
element.find('input[ng-model="foo"]')).click();
$(element.find('.search-result .suppr-button')[1]).click();
```
focus
```javascript
element.find('input').triggerHandler('focus');
```
Formulaires :
* input
```javascript
 input.val('foo').change();  <---- XXXXX "change()" est obligatoire !!!
 input.val('foo').trigger('input');   <--- alternative
```
* select
```javascript
select.val(
   $(select.find('option')[1]).val()
).change();
scope.$digest();
```
* checkbox
```javascript
Input.click();
$scope.$digest();
```


##### à trier
```javascript
attr(name[, value])
prop(name[, value])
css(name[, value])
expect($('body')).to.have.css('background-color', '#ffffff');

data(name[, value])
expect($('body')).to.have.data('foo', 'bar');
expect($('body')).to.have.data('foo').match(/bar/);

class(className)h
expect($('body')).to.have.class('foo')

visible   expect($('.year')).to.be.visible;
hidden
selected
checked
enabled
disabled
empty
exist
```

### Problèmes rencontrés

#### je ne trouve pas l'élément dans le DOM
* Est-il bien où l'on croit ? Certains widgets (modales, selecteurs...) ajoutent leur HTML à la racine.
* Est-il déjà visible ? Les animations retardent l'apparition, voir l'ajout du composant dans le DOM.
  * http://www.yearofmoo.com/2013/08/remastered-animation-in-angularjs-1-2.html#enabling-disabling-animations

#### tester la visibilité
La visibilité peut s'hériter d'un parent et être obtenue via plusieurs techniques :
* hidden
* display: none
* sortie de champ
Il faut donc idéalement tester plusieurs techniques et remonter sur les parents...
```javascript
expect(element).to.have.class('ng-hide')
expect(element).to.have.css('display', 'none');  <-- pas l'air de marcher si obtenu via ng-hide !?
```

### Error: Unflushed requests
Comment savoir quelles requêtes ne sont pas flushées ???

## Tests e2e /  [[protractor]]
Présentation
* +++ bonne présentation du fonctionnement http://blog.durandal.io/2015/02/16/end-to-end-testing-with-aurelia-and-protractor/
* +++ http://ramonvictor.github.io/protractor/slides/ "Writing end-to-end tests has never been so fun"
* http://angular.github.io/protractor/#/
* https://github.com/angular/protractor
* https://github.com/angular/protractor/blob/master/docs/faq.md

Voir aussi [[Webdriver]]

Références
* http://angular.github.io/protractor/#/api
* https://github.com/angular/protractor/blob/master/docs/referenceConf.js
* +++
  * https://github.com/angular/protractor/blob/master/CHANGELOG.md
  * https://github.com/SeleniumHQ/selenium/blob/master/javascript/node/selenium-webdriver/CHANGES.md

À trier
* http://www.ng-newsletter.com/posts/practical-protractor.html

### Concepts
http://googletesting.blogspot.fr/2015/04/just-say-no-to-more-end-to-end-tests.html

*"Unlike a WebElement, an ElementFinder will wait for angular to settle before performing finds or actions."*

### Locators
http://angular.github.io/protractor/#/api?view=ProtractorBy

```javascript
by.model('article.title')
by.css('.article-header .btn-save')
by.binding('$sce.trustAsHtml(article.title || article.readonly.title)')
by.buttonText('Save')
by.partialButtonText('Save')
by.repeater('cat in pets')
by.cssContainingText('.pet', 'Dog')
by.options('c for c in colors')
```

* *binding* 	Find an element by binding.
```javascript
by.binding('person.name')  <span>{{person.name}}</span> <span ng-bind="person.name"></span>
```
* *exactBinding* 	Find an element by exact binding.
```javascript
by.exactBinding('person_phone|uppercase')  <span>{{person_phone|uppercase}}</span>
```
* *model* 	Find an element by ng-model expression.
```javascript
by.model('person.name')   <input type="text" ng-model="person.name"/>
```
* *buttonText* 	Find a button by text.
```javascript

```
* *partialButtonText* 	Find a button by partial text.
```javascript
by.partialButtonText('Save')   <button>Save my file</button>
```
* *repeater* 	Find elements inside an ng-repeat. Très puissant, voir doc complète : http://angular.github.io/protractor/#/api?view=ProtractorBy.prototype.repeater
```javascript
by.repeater('cat in pets')   <div ng-repeat="cat in pets">
```
* *cssContainingText* 	Find elements by CSS which contain a certain string.
```javascript
by.cssContainingText('.pet', 'Dog')   <li class="pet">Dog</li>
```
* *options* 	Find an element by ng-options expression.
```javascript
by.options('c for c in colors')   <select ng-model="color" ng-options="c for c in colors">
```


### détecter les erreurs client
https://github.com/angular/protractor/issues/353

### lanceur
TODO

### commandes

#### sélectionner
```javascript
element(...)        --> ElementFinder
element(...).all()  --> ElementArrayFinder
browser           --> Protractor
                  --> Alert
element
element(...).element(...);
```

```javascript
element.all
var list = element.all(by.css('.items li'));
expect( list.get(0).getText() ).to.equal('First');
element.all(...).first();   last()  count()
element.all( by.css('.items li') ).each(function(element) {    map(...)  filter(...)   reduce(...)
  // Will print First, Second, Third.
  element.getText().then(console.log);
});
```

```javascript
expect( element(...).isPresent() ).to.be.true;
expect( element(...).isElementPresent() ).to.be.true;  <-- wait for Angular
```

```javascript
element(by.css('.article-header .btn-save')).isEnabled().then(function (isEnabled) {
  return !isEnabled;
});
```

```javascript
var locator = by.css('.panel-foo');
var el = element(panel.locator);
```

#### pauses / attentes
```javascript
browser.debugger()
browser.pause()
browser.sleep( 10 * 1000)
```

```javascript
browser.driver.wait(protractor.until.elementIsVisible(el)).then(function() {
  console.log(new Date().getTime(), 'element visible');
});
```

```javascript
browser.driver.sleep(200) // wait extra 200ms for panel opening animation
.then(function() {
  console.log(new Date().getTime(), 'waited');
});
```

##### s'insérer dans le flot de promises de protractor
* http://spin.atomicobject.com/2014/12/17/asynchronous-testing-protractor-angular/

```javascript
 browser.controlFlow().execute(function createScreenshotsDir () {
   var deferred = protractor.promise.defer();

   async_stuff(function () {
     deferred.fulfill(true);
   });

   return deferred.promise;
 });
```

#### inspecter
```javascript
title.getText();   <-- HTML / DOM
title.getAttribute('value')   <-- input
select.$('option:checked').getText()    http://stackoverflow.com/questions/18401812/protractorjs-how-to-get-option-value-of-select-element
.getTagName
.getCssValue
.getAttribute
.getSize
.getLocation
.isEnabled
.isDisplayed
.getOuterHtml .getInnerHtml
```

#### Agir
```javascript
title.sendKeys('blah');
selectHelper.selectByTextMatch( = return selectElement
  .element(by.cssContainingText('option', optionText))
  .click();
.submit
.clear
```

##### touches
en majuscule
```javascript
title.sendKeys('blah', protractor.Key.PAGE_UP, 'foo');
 NULL

 SHIFT
 CONTROL
 ALT
 COMMAND
 META

 ARROW_DOWN
 DOWN
 ARROW_LEFT
 LEFT
 ARROW_RIGHT
 RIGHT
 ARROW_UP
 UP

 ADD
 SUBTRACT
 MULTIPLY
 DIVIDE
 EQUALS

 DELETE
 BACK_SPACE
 CLEAR

 CANCEL
 DECIMAL
 ENTER
 ESCAPE
 F1 ... F12
 HELP

 HOME
 END

 INSERT
 NUMPAD0 ... NUMPAD9
 PAGE_DOWN
 PAGE_UP
 PAUSE
 RETURN
 SEMICOLON
 SEPARATOR
 SPACE
 TAB
```

#### divers, à trier
```javascript
browser.get('/articles/' + id + '/edit');
browser.driver.getCurrentUrl().then(function (url) {
  ...
});
browser.wait(function() { ... return true/false
```


### problèmes rencontrés

#### Maximum call stack size exceeded
Attention aux execute et evaluate

http://stackoverflow.com/questions/23430711/angular-protractor-executescript-executeasyncscript-maximum-call-stack-size-e/26035999#26035999

## Libs / plugins

Quasi officielles : http://angular-ui.github.io/ et aussi http://ngmodules.org/

* https://github.com/voronianski/ngKookies
i18n
* http://dev-blog.cloud-spinners.com/2014/02/angular-js-localization-with-require-js.html
* http://dailyjs.com/2014/04/08/angular-localize/
Routage
* http://angular-ui.github.io/ui-router/site/#/api/ui.router
Sélection
* http://jtrussell.github.io/angular-selection-model/
infinite scroll
* http://lorenzofox3.github.io/lrInfiniteScroll/
Tree
* http://lorenzofox3.github.io/smart-table-website/  (http://stackoverflow.com/questions/11854514/is-it-possible-to-make-a-tree-view-with-angular)
Activité
* http://labs.voronianski.com/ngActivityIndicator.js/

À investiguer :
```javascript
   "angular-animate": "1.3.0-beta.6",
   "angular-bootstrap-datepicker": "git://github.com/lemonde/angular-bootstrap-datepicker#1.1.0",
   "angular-contenteditable": "0.3.6",
   "angular-draganddrop": "0.1.4",
   "angular-notification": "0.2.3",
   "angular-primus": "0.2.2",
   "angular-resource": "1.3.0-beta.6",
   "angular-ui-select2": "0.0.5",
   "angularjs-file-upload": "1.2.8",
   "angularjs-truncate": "#master",
```

## SEO
* +++récent https://weluse.de/blog/angularjs-seo-finally-a-piece-of-cake.html
* https://coderwall.com/p/vqpfka
* http://www.ng-newsletter.com/posts/serious-angular-seo.html

## Déploiement
http://stackoverflow.com/questions/22050483/continuous-hot-deployment-of-an-angular-web-app


## Outils
* Angular Scope Inspector https://chrome.google.com/webstore/detail/angular-scope-inspector/aaglpchhlnofjbbpopfdfgllfkhnljnl
* http://ng-inspector.org/
* batarang

## Problèmes rencontrés

### inspecter le scope dans le navigateur
Dans chrome, inspecter un élément, puis :
```javascript
angular.element($0).scope()
```
ou
```javascript
$('body').scope();
```
Pour avoir le root scope :
```javascript
angular.element($0).injector().get('$rootScope')
angular.element($0).scope().$root
```

### [$injector:unpr] Unknown provider: $stateParamsProvider <- $stateParams
Il faut inclure le module angular 'ui.router'

### Error: [$rootScope:inprog] $apply already in progress
https://docs.angularjs.org/error/$rootScope/inprog

Veut bien dire ce que ça veut dire. Mais pour une fois, la stack trace est normalement exploitable !

Si besoin, wrapper le code problématique :
```javascript
setTimeout(function() {
  xyz
});
```

### formulaire : empty ng-model fields get undefined
http://stackoverflow.com/questions/26138146/why-angular-sets-undefined-to-empty-ng-model-fields


## à trier
* "Google, Twitter, and AngularJS" http://dailyjs.com/2013/04/11/angularjs-1/
* http://maxlab.fr/blog/2013/03/angularjs-requirejs-seed/
* http://dailyjs.com/2013/06/07/angular-svg
* https://blog.backlift.com/entry/angular-tut2
* http://www.dreamfactory.com/angularjs-example
* http://tech.pro/tutorial/1357/phonegap-and-angularjs-in-app-browser
* https://github.com/jmcunningham/AngularJS-Learning
* http://net.tutsplus.com/tutorials/javascript-ajax/building-a-web-app-from-scratch-in-angularjs/
* http://glennstovall.com/blog/2013/06/27/angularjs-an-overview/
* http://blog.testdouble.com/posts/2013-06-26-what-polymer-and-angular-tell-us-about-the-future-success-of-the-web-platform-and-javascript-frameworks.html
* http://mircozeiss.com/building-offline-applications-with-angularjs-and-pouchdb/
* http://stackoverflow.com/questions/14994391/how-do-i-think-in-angularjs-emberjs-or-other-client-mvc-frameworks-if-i-have
* http://joelhooks.com/blog/2013/08/18/configuring-dependency-injection-in-angularjs/
* http://joelhooks.com/blog/2013/07/27/using-angularjs-stop-using-jquery-as-a-crutch/
* http://angular-tips.com/blog/2013/08/why-does-angular-dot-js-rock/
* http://branchandbound.net/blog/web/2013/08/some-angularjs-pitfalls/
* https://blog.twitter.com/2013/new-tweets-per-second-record-and-how
* http://www.rtorr.com/an-angular-workflow-part-1/
* http://www.to-string.com/2013/04/20/the-backbonejs-way-of-thinking
* http://blog.revolunet.com/angular-for-mobile

Optimisation
* http://blog.scalyr.com/2013/10/31/angularjs-1200ms-to-35ms/