Voir aussi [[javascript]], [[sinon]], [[mocha]], [[webdriver]], [[AngularJS#Test]]...

## Introduction

Site officiel
* http://chaijs.com/api/bdd/
Extensions commodes :
* https://github.com/chaijs/chai-jquery
* https://www.chaijs.com/plugins/sinon-chai/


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
XXX TO REVIEW
```javascript
expect([ 1, 2, 3]).to.have.lengthOf(3);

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

### promise
MIND THE `return`!
```typescript
return expect(ↆresult).to.eventually.be.rejectedWith('unhandled-rejection')

return Promise.all([
	expect(ↆresult).to.have.deep.property('data', 'All good, test of no error'),
	expect(ↆresult).not.to.have.deep.property('error'), // none
	expect(ↆresult).not.to.have.deep.property('meta'), // this should be removed, internal/debug use only
	expect(ↆresult).not.to.have.deep.property('v'), // same
])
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
* https://github.com/suchipi/chai-jest-snapshot

