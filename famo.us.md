Voir aussi [[javascript]], [[html]], [[css]], [[svg]]...

## Introduction
* http://famous.org/
* http://famous.org/docs/
* https://github.com/Famous/famous
* ...

* XXX pivot :-( http://techcrunch.com/2015/11/06/nopen-source/

## 0.3.5
* http://deprecated.famous.org (anciennement https://famo.us/)
* http://deprecated.famous.org/docs
* polyfills safari https://github.com/FamousArchives/polyfills

Exemples :
* +++ interactifs https://famous-views.meteor.com/
* https://github.com/Famous/examples
```javascript
git clone https://github.com/Famous/examples.git --recursive famous_examples
```
* vieux ? http://codepen.io/befamous/public/
* vs sencha touch http://www.joshmorony.com/the-potentially-game-changing-html5-framework-famo-us-has-launched/

Présentations
* http://www.forbes.com/sites/anthonykosner/2014/02/15/web-apps-raise-the-ceiling-above-html5-as-famo-us-recreates-facebooks-paper/
* http://blog.percolatestudio.com/engineering/the-future-of-javascript-animation-with-famous/
* par IBM http://www.ibm.com/developerworks/library/wa-famous/index.html

FAQ
* Part 1 https://docs.google.com/document/d/1DE_26fh9nYbU2xYcrxPWFLjC5Lc1M-0vf2L-qTmuoqw/edit#heading=h.ygq0141k9r8s
* Part 2 https://docs.google.com/document/d/1aC461kM855a66SzFT_TG8sHpQxqDWy-4yH2XfLBxtTk/edit

Aide
* S/O : http://stackoverflow.com/questions/tagged/famo.us

Critique / advocacy
* http://blog.siliconpublishing.com/2013/12/the-famo-us-controversy/
* http://developer.telerik.com/featured/did-famous-finally-get-it-right/

## Utilisation
...

### Création d'un projet
Comme indiqué sur [https://github.com/Famous/famous github]

```javascript
npm install -g yo grunt-cli bower generator-famous
mkdir newProject
cd newProject
yo famous
grunt serve
```
+ qq modifs :
* pour dev local, dans grunt\connect.js :
```javascript
hostname: grunt.option('hostname') || '0.0.0.0'
```
* virer le lint : grunt\eslint.js et grunt\jscs.js
* pour heroku :
  * server.js
  * Procfile

### Avec [[AngularJS]]
Ne fonctionne qu'avec Famous 0.3.5 et AngularJS ~1.3 !
* Site officiel avec intro http://famo.us/integrations/angular/
* repo officiel https://github.com/Famous/famous-angular
* doc
  * http://famo.us/integrations/angular/docs/api/
  * aller voir aussi le code https://github.com/Famous/famous-angular/tree/master/src/scripts/directives
  * Famous university http://deprecated.famous.org/university/home/#/famous-angular
* autre intro http://thomasstreet.com/blog/famous-angular/2014/04/28/famous-angular.html

Récupérer les libs famo.us

```javascript
var Transform = $scope.Transform = $famous['famous/core/Transform'];
var Transitionable = $famous['famous/transitions/Transitionable'];

var SLIDE_DURATION_MS = 250;
var slide_transitionable = new Transitionable([0, 0, 0]);

function on_screen_size_update() {
  $scope.$evalAsync(function () {
    slide_transitionable.set([-1 * translation_x * index, 0, 0], {
      duration: SLIDE_DURATION_MS,
      curve: 'easeInOut'
    });
  ...
```

## Concepts
* app (fa-app)
* surface (fa-surface)
* ContainerSurface (fa-container-surface)
* modifier (fa-modifier)
* XXX alignement et origine
  * http://famo.us/docs/reference/pages/0.3/positioning.html
  * attention aux tailles parent + enfants

## Modifiers

### StateModifier
https://famo.us/docs/api/latest/modifiers/StateModifier
* opacity
* transform
  * translate
  * scale
  * rotate
* align "specifies the anchor location on the parent element."
* origin "specifies the anchor location on the child element." "Origin is also the point about which transforms get applied."
* duration

```javascript
<fa-modifier fa-transform="Transform.behind">
  <fa-surface class="app-background"></fa-surface>
</fa-modifier>

<fa-modifier fa-transform="Transform.inFront">

$scope.Transform = $famous['famous/core/Transform'];
```


```javascript
var stateModifier = new StateModifier({
  opacity: 0.5,
  transform: Transform.translate(150, 100, 0),
  transform: Transform.scale(1, 3, 1),
  align: [0.5, 0.5],
  origin: [0.5, 0.5],
  { duration : 1000, curve: 'easeInOut' }
});
```

![positionsfamous](https://cloud.githubusercontent.com/assets/603503/11169483/e124cb20-8bb9-11e5-841f-8e04baf871d7.png)

```javascript
this.header_surface
.add(new StateModifier({
  origin: [0.5, 0.5],
}))
.add(new Surface({
  content: 'gHeadery',
  size: [true, true],
  classes: [ 'header-title' ]
}));
```

ngFamous :
```javascript
<fa-modifier fa-origin="[.5, .5]" fa-align="[.5, .5]">
  <fa-surface fa-size="[300,300]">
    This will be shown on screen.
  </fa-surface>
</fa-modifier>
```

```javascript
fa-rotate       Array of numbers or function returning an array of numbers to which this Modifier's rotate should be bound.
fa-rotate-x     Number or function returning a number to which this Modifier's rotateX should be bound
fa-rotate-y     Number or function returning a number to which this Modifier's rotateY should be bound
fa-rotate-z     Number or function returning a number to which this Modifier's rotateZ should be bound
fa-scale        Array of numbers or function returning an array of numbers to which this Modifier's scale should be bound
fa-skew         Array of numbers or function returning an array of numbers to which this Modifier's skew should be bound
fa-about-origin Array of arguments (or a function returning an array of arguments) to pass to Transform.aboutOrigin
fa−perspective  Number or array returning a number to which this modifier's perspective (focusZ) should be bound.
fa-transform    Manually created Famo.us Transform object (an array) that can be passed to the modifier.  *Will override all other transform attributes.*
fa-opacity      Number or function returning a number to which this Modifier's opacity should be bound
fa-proportions  Two element array of [percent of width, percent of height] or function returning an array of numbers to which this Modifier's proportions should be bound
fa-size         Array of numbers (e.g. [100, 500] for the x- and y-sizes) or function returning an array of numbers to which this Modifier's size should be bound
fa-origin       Array of numbers (e.g. [.5, 0] for the x- and y-origins) or function returning an array of numbers to which this Modifier's origin should be bound
fa-align        Array of numbers (e.g. [.5, 0] for the x- and y-aligns) or function returning an array of numbers to which this Modifier's align should be bound
fa-transform-order  Optional array of strings to specify which transforms to apply and in which order. (e.g. `fa-transform-order="['rotateZ', 'translate', 'scale']"`)  Default behavior is to evaluate all supported transforms and apply them in alphabetical order.
```

### transformations

```javascript
   transform: Transform.translate(150, 100, 0)
```

## Views
???

* DeviceView (ipad, iphone)
* SlideshowView
* lightbox famous/views/Lightbox *"The lightbox widget transitions swaps in and out renderables with a transition in between."*

```javascript
var lightboxOptions = {
 inOpacity: 1,
 outOpacity: 1,
 inTransform: Transform.translate(320,0, 0),
 outTransform: Transform.translate(-320, 0, 1),
 inTransition: { duration: 400, curve: Easing.outBack },
 outTransition: { duration: 150, curve: Easing.easeOut }
};
```

### ScrollView
* http://stackoverflow.com/questions/23461051/how-to-add-scrollbars-on-a-famo-us-scrollview

## Composition de view, surface, etc.
...

## Animation
* Easing http://jqueryui.com/resources/demos/effect/easing.html
Famo.us/Angular :
```javascript
linear
easeIn
easeOut
easeInOut
easeOutBounce
spring
```
Famo.us standard (http://deprecated.famous.org/university/lessons/#/famous-101/animating/3)
```javascript
   inQuad
   outQuad
   inOutQuad
   inCubic
   outCubic
   inOutCubic
   inQuart
   outQuart
   inOutQuart
   inQuint
   outQuint
   inOutQuint
   inSine
   outSine
   inOutSine
   inExpo
   outExpo
   inOutExpo
   inCirc
   outCirc
   inOutCirc
   inElastic
   outElastic
   inOutElastic
   inBack
   outBack
   inOutBack
   inBounce
   outBounce
   inOutBounce
```

### Chaining Animations
Chaining animations is really easy in Famo.us--simply call .setTransform() again with the next transform in the animation sequence. The state modifier's current animation will finish before executing the next.

Note that this method only works for chaining .setTransform() on the same state modifier. If you want to chain animations between modifiers, use a completion callback.

Note that if we call halt() on the first animation, the second animation will begin immediately.

### à trier
* http://stackoverflow.com/questions/23522347/centered-surface-transform-in-famo-us
* http://stackoverflow.com/questions/23485299/famo-us-combining-2-transforms-to-run-at-the-same-time

## Évènements
https://famo.us/university/famous-101/eventing
* Surface events
```javascript
   click
   mousedown
   mousemove
   mouseup
   mouseover
   mouseout
   touchstart
   touchmove
   touchend
   touchcancel
   keydown
   keyup
   keypress
```
* Engine events
* Program events

## Techniques

### Dimensions
(leçon "displaying content")
* Specify size in pixels with [x, y]
* Specify size in only one dimension with [undefined, y] or [x, undefined]
* Have the surface auto-size according to the content with [true, true]


### centrage horizontal
pour du texte :
```javascript
properties: {
  textAlign: 'center',
}
```
mais attention, il faut une largeur fixée !

### centrage vertical
??

### Rappel des CSS properties
```javascript
 properties: {
   color: 'white',
   textAlign: 'center',
   backgroundColor: '#FA5C4F'
 }
```


## Libs

famous-flex :
* https://github.com/IjzerenHein/famous-flex
* http://viz-co.de/integration-of-famo-us-flex-into-famo-usangular/
* https://github.com/IjzerenHein/famous-flex-chat


## Web apps

### iOS
http://9to5mac.com/2014/06/03/ios-8-webkit-changes-finally-allow-all-apps-to-have-the-same-performance-as-safari/?utm_source=javascriptweekly&utm_medium=email

TODO

### Android
TODO


## à trier
Techniques
* http://stackoverflow.com/questions/23315426/famo-us-and-landscape-orientation
* http://stackoverflow.com/questions/23140046/what-is-the-best-pattern-for-responsive-apps-in-famo-us
* http://stackoverflow.com/questions/23583896/surface-order-is-messed-when-switching-back-with-famo-us-rendercontroller

Concurrents ?
* http://julian.com/research/velocity/index.html

http://thomasstreet.com/blog//famous-angular/2014/04/28/famous-angular.html