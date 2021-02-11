voir aussi [[react]], [[programmation fonctionelle]]

## Intro
cf. talk "comme une feuille excel"
* http://www.reactivemanifesto.org/
* +++ "the intro to reactive programming you've been missing" https://gist.github.com/staltz/868e7e9bc2a7b8c1f754



## Observables (RxJS)

### intro
* +++ 2020 https://dev.to/rxjs/observables-reactive-programming-and-regret-4jm6
* https://toddmotto.com/rxjs-observables-observers-operators
* +++ https://github.com/ReactiveX/rxjs/blob/master/doc/observable.md
* ++ http://reactivex.io/rxjs/manual/overview.html
* + http://staltz.com/how-to-debug-rxjs-code.html

```javascript
const obs$ = Rx.Observable.create((observer) => {
  observer.next(1)
  // either:
  observer.error(new Error('404'))
  observer.complete()
})
observable.subscribe(
  value => console.log(value),
  err => console.error(value),
  () => console.log('this is the end')
)
```

Concepts
- Observable, API http://reactivex.io/rxjs/class/es6/Observable.js~Observable.html
  - ~"generalization of functions"
  - hot & cold
    * http://blog.thoughtram.io/angular/2016/06/16/cold-vs-hot-observables.html#caveat-http-with-observables
    * http://davesexton.com/blog/post/Hot-and-Cold-Observables.aspx
- Operator
  * +++ http://rxmarbles.com/
- Observer
- Subject (for multicast)
  - http://davesexton.com/blog/post/To-Use-Subject-Or-Not-To-Use-Subject.aspx
  - "using subjects" https://msdn.microsoft.com/en-us/library/hh242970(v=vs.103).aspx
  - don't like subjects https://social.msdn.microsoft.com/Forums/en-US/bbf87eea-6a17-4920-96d7-2131e397a234/why-does-emeijer-not-like-subjects
  - PublishSubject: ...
  - ReplaySubject: ...
  - BehaviorSubject: “has a notion of "the current value". It stores the latest value emitted to its consumers, and whenever a new Observer subscribes, it will immediately receive the "current value" from the BehaviorSubject”
  - AsyncSubject: “only the last value of the Observable execution is sent to its observers, and only when the execution completes”
- Subscription
- Scheduler


* debugging https://blog.angularindepth.com/debugging-rxjs-4f0340286dd3

Important
* Beware of purity ! new Observer instance lazy-created on each subscribe !
  * so can (should) be disposed of !
* completion
* stream of values != changing values (semantics !)
*

## TOSORT
### ReactiveX
http://reactivex.io/rxjs/

* https://github.com/Reactive-Extensions/RxJS
* http://xgrommx.github.io/rx-book/content/observable/index.html
* http://rxmarbles.com/
* http://reactivex.io/
* https://github.com/Reactive-Extensions/RxJS/tree/master/doc

Tutos
* https://github.com/Reactive-Extensions/RxJSKoans
* The introduction to Reactive Programming you've been missing https://gist.github.com/staltz/868e7e9bc2a7b8c1f754
* une intro avec schémas http://futurice.com/blog/top-7-tips-for-rxjava-on-android
* https://medium.com/@andrestaltz/2-minute-introduction-to-rx-24c8ca793877
* https://github.com/Reactive-Extensions/RxJS/tree/master/doc#getting-started-with-rxjs

http://reactivex.io/rxjs/manual/overview.html#observable

