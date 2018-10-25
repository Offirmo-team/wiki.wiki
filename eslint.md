Voir aussi [[javascript]], [[tslint]], [[jshint]]

## Introduction

Officiel
* https://eslint.org/

Tuto
* https://medium.com/the-node-js-collection/why-and-how-to-use-eslint-in-your-project-742d0bc61ed7


## Utilisation

### options
* getting started https://eslint.org/docs/user-guide/getting-started
* bon départ:
  * `yarn add -D eslint` ou `npm install eslint --save-dev`
  * `./node_modules/.bin/eslint --init`
* liste des options https://eslint.org/docs/rules/
* cascade d'options
* rules: `off` -> `warn` -> `error`
* Good envs: `"env": { … }`: `browser`, `node`, `shared-node-browser`, `mocha` https://eslint.org/docs/user-guide/configuring#specifying-environments
* Good rules
  * `'no-console': 'warn',`

### rules
* `Severity should be one of the following: 0 = off, 1 = warn, 2 = error`
* alternative (plus lisible): `off`, `warn` or `error`
* complex `'linebreak-style': ['error', 'unix'],`

### désactivations locales

Comment outrepasser (seulement quand c'est vraiment légitime !) certains messages :
* https://eslint.org/docs/user-guide/migrating-from-jscs#disabling-rules-inline
* https://github.com/eslint/eslint/issues/6903
* https://stackoverflow.com/questions/27732209/turning-off-eslint-rule-for-a-specific-line


```javascript
/* global foo */
/* eslint-disable */
...
/* eslint-enable */

...


var thing = new Thing(); // eslint-disable-line
var thing = new Thing(); // eslint-disable-line no-use-before-define

/* eslint-disable */
...
/* eslint-enable */


/* eslint-disable no-alert, no-console */
alert('foo');
console.log('bar');
/* eslint-enable no-alert, no-console */

```

Pour un dossier entier:
`.eslintrc.js`
```
module.exports = {
    root: false,
    extends: '../.eslintrc.js',

    rules: {
        'foo': 'warn',
        'bar': 'off',
    },
};
```


## plugins
`yarn add -D eslint-plugin-node eslint-plugin-json eslint-plugin-mocha eslint-plugin-chai-expect eslint-plugin-react eslint-plugin-import eslint-plugin-eslint-comments eslint-plugin-promise
`

* https://github.com/mysticatea/eslint-plugin-node
* https://github.com/azeemba/eslint-plugin-json
* https://github.com/lo1tuma/eslint-plugin-mocha
* https://github.com/turbo87/eslint-plugin-chai-expect
* https://github.com/yannickcr/eslint-plugin-react
* https://prettier.io/docs/en/eslint.html
* https://github.com/benmosher/eslint-plugin-import
* https://github.com/mysticatea/eslint-plugin-eslint-comments
* https://github.com/xjamundx/eslint-plugin-promise

À tester
* https://github.com/amilajack/eslint-plugin-compat
* https://github.com/babel/eslint-plugin-babel

## avancé

### typescript
* https://github.com/eslint/typescript-eslint-parser
`yarn add -D typescript-eslint-parser eslint-plugin-typescript`

### intégration avec prettier
`yarn add -D eslint-plugin-prettier`
