Voir aussi [[flux]], [[reactive programming]], [[appli web]], [[javascript]], [[AngularJS]]...

## Introduction

Site officiel  http://facebook.github.io/react/

Tutoriels

React
* ++ https://egghead.io/series/react-fundamentals
* ++ https://camjackson.net/post/9-things-every-reactjs-beginner-should-know
* http://facebook.github.io/react/docs/getting-started.html
  * http://facebook.github.io/react/docs/tutorial.html
* http://blog.risingstack.com/the-react-way-getting-started-tutorial/

Flux / redux
* https://code-cartoons.com/latest
  1. https://code-cartoons.com/a-cartoon-guide-to-flux-6157355ab207
  1. https://code-cartoons.com/hot-reloading-and-time-travel-debugging-what-are-they-3c8ed2812f35
  1. https://code-cartoons.com/a-cartoon-intro-to-redux-3afb775501a6
* https://egghead.io/series/getting-started-with-redux



## Installation

* `jspm install react react-dom`
* dev-tool
  * chrome https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi/

## concepts

* jsx
* flux
* reconciliation
* Autobinding
* backing instances
* components https://facebook.github.io/react/docs/component-specs.html
  * props .propTypes .defaultProps .children
    * React.PropTypes .string .number 
  * state
  * lifecycle
* stateless functions https://facebook.github.io/react/docs/reusable-components.html#stateless-functions


### API de base
```jsx
var foo = React.createElement('li', null, 'First Text Content');
ReactDOM.render(foo, document.getElementById('example'));
```

### JSX
* http://facebook.github.io/react/docs/jsx-in-depth.html
* http://facebook.github.io/react/docs/jsx-gotchas.html

```jsx
// To render an HTML tag, just use lower-case tag names in JSX:

var myDivElement = <div className="foo" />;
ReactDOM.render(myDivElement, document.getElementById('example'));

// To render a React Component, just create a local variable that starts with an upper-case letter:

var MyComponent = React.createClass({/*...*/});
var myElement = <MyComponent someProperty={true} />;
ReactDOM.render(myElement, document.getElementById('example'));

// React's JSX uses the upper vs. lower case convention to distinguish between local component classes and HTML tags.
```
Attribute Expressions, Boolean Attributes, Child Expressions, Comments :
```jsx
<Person name={window.isLoggedIn ? window.name : ''} />
<input type="button" disabled={true} />
<Container>{window.isLoggedIn ? <Nav /> : <Login />}</Container>
  <Nav>
    {/* child comment, put {} around */}
    <Person
      /* multi
         line
         comment */
      name={window.isLoggedIn ? window.name : ''} // end of line comment
    />
  </Nav>
```
HTML Entities, Custom HTML Attributes
```jsx
<div dangerouslySetInnerHTML={{__html: 'First &middot; Second'}} />
<div data-custom-attribute="foo" />
```

### props
https://facebook.github.io/react/docs/reusable-components.html#prop-validation


## stack
react n'est qu'un composant, il faut bâtir sa stack
* https://github.com/coryhouse/react-slingshot


## Utilisation

### test
https://github.com/airbnb/enzyme


## Redux
* http://redux.js.org/
* rationale http://stackoverflow.com/questions/32461229/why-use-redux-over-facebook-flux/32920459#32920459
* downsides http://stackoverflow.com/questions/32021763/what-could-be-the-downsides-of-using-redux-instead-of-flux/32916602#32916602
* ++ simplest react-redux example https://github.com/jackielii/simplest-redux-example/blob/master/index.js


## react native
http://daily-javascript.com/articles/deco/


## Problèmes rencontrés

### Unknown DOM property class. Did you mean className
Utiliser className http://stackoverflow.com/questions/30968113/warning-unknown-dom-property-class-did-you-mean-classname

### Uncaught Error: Invariant Violation
http://stackoverflow.com/questions/25026399/uncaught-error-invariant-violation-findcomponentroot-110-unable-to

## À trier

* modèle complet https://github.com/pheuter/essential-react
* compilation d'articles
* prez Omnilog https://github.com/eferte/pres-reactjs
* https://github.com/burakcan/react-snowstorm
* http://blog.nparashuram.com/2015/12/react-web-worker-renderer.html
* https://github.com/pheuter/essential-react
* https://github.com/eferte/pres-reactjs
* https://blog.risingstack.com/the-react-way-getting-started-tutorial/

