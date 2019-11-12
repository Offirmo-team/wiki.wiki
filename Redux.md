Voir aussi [[flux]], [[react]], [[appli web]], [[javascript]]...

An implementation of the [CQRS](http://martinfowler.com/bliki/CQRS.html) pattern

http://redux.js.org/

## Introduction
À apprendre dans l'ordre :

1. https://code-cartoons.com/a-cartoon-guide-to-flux-6157355ab207
1. https://code-cartoons.com/hot-reloading-and-time-travel-debugging-what-are-they-3c8ed2812f35
1. https://code-cartoons.com/a-cartoon-intro-to-redux-3afb775501a6
1. practice !
1. redux dev tools !
1. redux middlewares https://medium.com/@meagle/understanding-87566abcfb7a#.i9kbx5j3c
  * redux-logger
  * redux-thunk
1. react-router-redux https://github.com/reactjs/react-router-redux (need to know react-router)
1. redux cursors


Advocacy
* 2019 https://www.reddit.com/r/reactjs/comments/dsfio6/dan_abramov_doesnt_like_redux_anymore/
* 2016 https://staltz.com/some-problems-with-react-redux.html [copie](https://docs.google.com/document/d/1nNExwHpcnDKamL9cVTy3iQd0bClNaqHCtlfQSnMX_bw/edit)


Intéressants :
* do we need it? https://medium.com/@dan_abramov/you-might-not-need-redux-be46360cf367
* rationale http://stackoverflow.com/questions/32461229/why-use-redux-over-facebook-flux/32920459#32920459
* downsides http://stackoverflow.com/questions/32021763/what-could-be-the-downsides-of-using-redux-instead-of-flux/32916602#32916602
* ++ simplest react-redux example https://github.com/jackielii/simplest-redux-example/blob/master/index.js
* ++ tuto par l'auteur https://egghead.io/series/getting-started-with-redux
?series=getting-started-with-redux https://github.com/tayiorbeii/egghead.io_redux_course_notes


### concepts
Voir aussi [[flux]]
* store
* reducer, reduces combination
* dispatch
* action creator


## Utilisation
`npm i --save redux react-redux flux-standard-action redux-actions`

exemples officiels : https://github.com/reactjs/redux/tree/master/examples

```js
const reducer = (state = 0, action) => {
  switch (action.type) {
    case 'INCREMENT':
      return state + 1;
    case 'DECREMENT':
      return state - 1;
    default:
      return state;
  }
}

import { createStore } from 'redux'

const store = createStore(reducer)

store.getState()
store.dispatch({ type : 'INCREMENT' })
store.subscribe(<callback>)
```

## recettes

### DB

#### unique ids

### CRUD



## Intégrations

### react
http://redux.js.org/docs/basics/UsageWithReact.html

### Angular