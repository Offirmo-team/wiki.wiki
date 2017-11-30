Voir aussi [[javascript]], [[sinon]], [[mocha]], [[webdriver]], [[AngularJS#Test]]...

## Introduction

Site officiel
* http://chaijs.com/api/bdd/
Extensions commodes :
* https://github.com/chaijs/chai-jquery


## Recettes

All https://docs.google.com/spreadsheets/d/1qaRhEWk2SelW7ORe1CL1yUjyL5Jj5w9uCtqvgS9RgDg

### Exceptions

Tester l'émission directe
```javascript
var tempfn = function() { out.process_request(request, result_deferred); };
tempfn.should.throw(Error, "Can't process requests : this adapter is stopped.");
```

Ou via une callback node
```javascript
function(err) {
  expect( err ).to.be.an.instanceof(Error);
  expect( err ).to.have.property('message', 'toto');
  ...
```

### longueur
(fonctionne aussi sur les strings)
```javascript
expect([ 1, 2, 3]).to.have.length(3);

expect([ 1, 2, 3 ]).to.have.length.above(2);
expect([ 1, 2, 3 ]).to.have.length.of.at.least(3);
expect([ 1, 2, 3 ]).to.have.length.below(4);
expect([ 1, 2, 3 ]).to.have.length.of.at.most(3);
```

### Tableaux

```javascript
expect([1,2,3]).to.include(2);

expect([{ id: 1 }]).to.deep.include.members([{ id: 1 }]);
```

### Objets

```javascript
expect({ foo: 'bar' }).to.deep.equal({ foo: 'bar' });
expect({ foo: 'bar' }).to.eql({ foo: 'bar' });

expect({ foo: 'bar' }).to.include.keys('foo');
expect({}).to.be.empty;

expect({ foo: 'bar' }).to.have.property('foo');
expect({ foo: 'bar' }).to.have.property('foo', 'bar');

expect('test').to.have.ownProperty('length');

expect({ foo: 1, bar: 2 }).to.have.keys(['foo', 'bar']);
expect({ foo: 1, bar: 2, baz: 3 }).to.contain.keys('foo', 'bar');
```

```javascript
// possible de descendre dans tableaux / objects
expect( complex ).to.have.deep.property('[1][2].tea', 'konacha');

// + chaînage
expect(deepObj).to.have.property('teas')
  .that.is.an('array')
  .with.deep.property('[2]')
    .that.deep.equals({ tea: 'konacha' });
```

### fonctions
```javascript
function Foo() {}
Foo.bar = function() {}
Foo.prototype.baz = function() {}

expect(Foo).itself.to.respondTo('bar');
expect(Foo).itself.not.to.respondTo('baz');
```

### local storage
pas propre à chai, mais tout sur la même page...

```javascript
   // spy and clean local storage
   beforeEach(function() {
     localStorage.clear();
     sinon.spy(localStorage, 'setItem');
     sinon.spy(localStorage, 'getItem');
   });
   afterEach(function() {
     localStorage.setItem.restore();
     localStorage.getItem.restore();
     localStorage.clear();
   });
```

### tester un debounce
pas propre à chai, mais tout sur la même page...

```javascript
   // make debounce testable
   var deferredDebounce = $q...
   beforeEach(function () {
     sinon.stub(_, 'debounce', function (cb) {
       return function() {
         var args = arguments;
         deferredDebounce.promise.then(function () {
           cb.apply(null, args);
         });
       };
     });
   });
   afterEach(function() {
     _.debounce.restore();
   });
```



## Plugins

### sinon
http://sinonjs.org/docs/

#### spy
http://sinonjs.org/docs/#spies

*A test spy is a function that records arguments, return value, the value of this and exception thrown (if any) for all its calls. A test spy can be an anonymous function or it can wrap an existing function.*

```javascript
var sinonSpy = sinon.spy();
expect( sinonSpy ).to.not.have.been.called;

expect( sinonSpy ).to.have.been.calledOnce;
expect( sinonSpy ).to.have.been.calledTwice;
expect( sinonSpy ).to.have.been.calledThrice;
```

```javascript
expect( sinonSpy ).to.have.been.calledWith(arg1, arg2, ...);

expect( sinonSpy.firstCall.args[0] ).to.equals(...);
.secondCall .thirdCall .lastCall
```

```javascript
sinonSpy.reset();
```

```javascript
sinon.spy(jQuery, "ajax");
jQuery.getJSON("/some/resource");
assert(jQuery.ajax.calledOnce);
jQuery.ajax.restore(); // Unwraps the spy
```

#### stub
http://sinonjs.org/docs/#stubs

*Test stubs are functions (spies) with pre-programmed behavior. They support the full test spy API in addition to methods which can be used to alter the stub’s behavior. As spies, stubs can be either anonymous, or wrap existing functions.*

```javascript
stub = sinon.stub().yields();
sinon.stub($.fn, 'show', function () { return this; });
sinon.stub().returns($q.when({ id: 3, type: 'image' })),
sinon.stub(config, 'get').withArgs('foo:bar').returns(42);
stub = sinon.stub(Foo.prototype, 'save').yields(null, { objets: [ { id: 42 } ]});
Foo.prototype.save.restore();
```

Ex. LocalStorage

#### mock
http://sinonjs.org/docs/#mocks

*Mocks (and mock expectations) are fake methods (like spies) with pre-programmed behavior (like stubs) as well as pre-programmed expectations. A mock will fail your test if it is not used as expected.*

#### mocker l'horloge (clock)
http://sinonjs.org/docs/#clock-api
```javascript
var clock;
beforeEach(function () {
  clock = sinon.useFakeTimers(0, 'Date'); // needed to have a reproducible timestamp
});

clock.tick(ms);

afterEach(function () {
  clock.restore();
});
```

## Problèmes rencontrés

### TypeError: Attempted to wrap find which is already wrapped
Arrive quand on re-stube une méthode déjà stubbée. Ne pas oublier de nettoyer ses stubs avec `restore()`.
