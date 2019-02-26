[[Tests unitaires|test unitaire]] en [[javascript]]. Voir aussi [[chai]], [[karma]], [[phantomJS]]...

## Introduction

Site officiel : https://mochajs.org/

## Écriture de tests

### Général
```javascript
if (typeof define !== 'function') { var define = require('amdefine')(module); }

define(
[
	'chai',
	'offirmo/restlink/response',
	'mocha'
],
function(chai, CUT) {
	'use strict';

	var expect = chai.expect;
	//chai.should(); beware IE
       chai.config.includeStack = true; // turn on stack trace
       chai.config.showDiff = true;
```

```javascript
	describe('restlink Response', function() {

		describe('instantiation', function() {

			it('should be instantiable', function() {
				var out = CUT.make_new();
				out.should.exist;
				out.should.be.an('object');
			});

```

### Asynchronicité
```javascript
it('should work', function(signalAsyncTestFinished) {
it('should work', function() { return <promise> }
```

Attendre fin de l'event loop:
```js
function currentEventLoopEnd() {
  return new Promise(resolve => setImmediate(resolve))
}
await currentEventLoopEnd()
```

Complètement contrôler le temps: https://sinonjs.org/releases/v7.2.4/fake-timers/
```js
import sinon from 'sinon'

beforeEach(function (){
  this.clock = sinon.useFakeTimers()
})
afterEach(function (){
  this.clock.restore()
})

it('should timeout', function() {
this.clock.tick(510);
})

```

### Forcer erreur
sync
```javascript
return false;
return new Error(...);
```

async
```javascript
done(new Error(...));
```

### Tests partagés
https://github.com/visionmedia/mocha/wiki/Shared-Behaviours

+ example dans generic_store.js

## Utilisation

### [[node.js]]
Si mis en [[Makefile]], juste faire :
```javascript
make
```

### navigateur
Page spécialement préparée : mocha.html

## Avancé

### débogage

```javascript
describe('a suite of tests', function(){
 this.timeout(500000);
```

* http://dailyjs.com/2013/08/22/mocha-debugger/

### after/beforeEach globaux
http://stackoverflow.com/questions/10561598/global-before-and-beforeeach-for-mocha

### interface interne
```
this.currentTest.title
this.currentTest.parent: {title: '...', parent: ...}

```



## Problèmes rencontrés

### Uncaught ReferenceError: describe is not defined
Vu lors d'une mauvaise initialisation de mocha :
* mocha est une variable globale et ne doit pas être issue de require('mocha')
* attendre le chargement complet
* mettre mocha en dépendance si nécessaire

### Error: Mismatched anonymous define() module
Erreur de chemin / nom de modules dans les deps require.js : vérifiez bien !