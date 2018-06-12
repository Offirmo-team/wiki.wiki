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

### désactivations locales

Comment outrepasser (seulement quand c'est vraiment légitime !) certains messages :
* https://eslint.org/docs/user-guide/migrating-from-jscs#disabling-rules-inline
* https://github.com/eslint/eslint/issues/6903
* https://stackoverflow.com/questions/27732209/turning-off-eslint-rule-for-a-specific-line


```javascript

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