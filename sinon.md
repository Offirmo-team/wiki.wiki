Voir aussi [[javascript]], [[chai]], [[mocha]]...


## Intro
http://sinonjs.org/

with chai: https://www.chaijs.com/plugins/sinon-chai/


## spy
http://sinonjs.org/releases/v4.1.2/spies/

*A test spy is a function that records arguments, return value, the value of this and exception thrown (if any) for all its calls. A test spy can be an anonymous function or it can wrap an existing function.*

```javascript
import sinon from 'sinon'
const sinonSpy = sinon.spy()
// spy = sinon.spy()
// spy = sinon.spy(myFunc)
// spy = sinon.spy(object, "method")
// spy = sinon.spy(object, "property", types)

expect( sinonSpy ).to.not.have.been.called

expect( sinonSpy ).to.have.been.calledOnce
expect( sinonSpy ).to.have.been.calledTwice
expect( sinonSpy ).to.have.been.calledThrice

expect(spy.callCount).to.equal(3)
expect(spy.notCalled)
spy.calledOnce
spy.calledThrice
```

```javascript
expect( sinonSpy ).to.have.been.calledWith(arg1, arg2, ...)

expect( sinonSpy.firstCall.args[0] ).to.equals(...)
.secondCall .thirdCall .lastCall
```

```javascript
sinonSpy.reset()
```

```javascript
sinon.spy(jQuery, "ajax")
jQuery.getJSON("/some/resource")
assert(jQuery.ajax.calledOnce)
jQuery.ajax.restore() // Unwraps the spy
```


## stub
http://sinonjs.org/releases/v4.1.2/stubs/

*Test stubs are functions (spies) with pre-programmed behavior. They support the full test spy API in addition to methods which can be used to alter the stub’s behavior. As spies, stubs can be either anonymous, or wrap existing functions.*

```javascript
stub = sinon.stub().yields()
sinon.stub($.fn, 'show').callsFake(function () { return this; })
sinon.stub().returns($q.when({ id: 3, type: 'image' }))
sinon.stub(config, 'get').withArgs('foo:bar').returns(42)
stub = sinon.stub(Foo.prototype, 'save').yields(null, { objets: [ { id: 42 } ]})
Foo.prototype.save.restore()
```

Ex. LocalStorage


## mock
http://sinonjs.org/docs/#mocks

*Mocks (and mock expectations) are fake methods (like spies) with pre-programmed behavior (like stubs) as well as pre-programmed expectations. A mock will fail your test if it is not used as expected.*

### mocker l'horloge (clock)
https://sinonjs.org/releases/v7.1.1/fake-timers/
```javascript
beforeEach(function () {
  this.clock = sinon.useFakeTimers({}) // needed to have a reproducible timestamp
})

this.clock.tick(ms)

afterEach(function () {
  this.clock.restore()
})
```


## sandbox

```js
let sandbox
beforeEach(() => { sandbox = sinon.createSandbox(); })
afterEach(() => sandbox.restore())

sandbox.stub(tenantContext, 'fetchCurrentUser').resolves(userAdminResponse);
```


## Problèmes rencontrés

### TypeError: Attempted to wrap find which is already wrapped
Arrive quand on re-stube une méthode déjà stubbée. Ne pas oublier de nettoyer ses stubs avec `restore()`.

