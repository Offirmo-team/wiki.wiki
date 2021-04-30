Voir aussi [[javascript]], [[tslint]], [[jshint]]

## Introduction
Site officiel https://eslint.org/


## Utilisation
Voir le monorepo !

* getting started https://eslint.org/docs/user-guide/getting-started
* Good envs: `"env": { … }`: `browser`, `node`, `shared-node-browser`, `mocha` https://eslint.org/docs/user-guide/configuring#specifying-environments

### rules
Référence:
* rules intégrées https://github.com/eslint/eslint/tree/master/docs/rules [alt](https://eslint.org/docs/rules/)
* rules [typescript](https://github.com/typescript-eslint/typescript-eslint/tree/master/packages/eslint-plugin/docs/rules)
* rules [promise](https://github.com/xjamundx/eslint-plugin-promise/tree/master/docs/rules)
* rules [node](https://github.com/mysticatea/eslint-plugin-node/tree/master/docs/rules)

Config:
* `Severity should be one of the following: 0 = off, 1 = warn, 2 = error`
* alternative (plus lisible): `off`, `warn` or `error`
* rules: `off` -> `warn` -> `error`
* complex `'linebreak-style': ['error', 'unix'],`

### désactivations locales

Comment outrepasser (seulement quand c'est vraiment légitime !) certains messages :
https://eslint.org/docs/user-guide/configuring#disabling-rules-with-inline-comments
* https://github.com/eslint/eslint/issues/6903
* https://stackoverflow.com/questions/27732209/turning-off-eslint-rule-for-a-specific-line

```javascript
/* global foo */

/* eslint-disable */
...
/* eslint-enable */
...

// eslint-disable-next-line no-console
console.log('bar'); // eslint-disable-line
console.log('bar'); // eslint-disable-line no-console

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

### custom
https://adevnadia.medium.com/custom-eslint-rules-typescript-monorepo-%EF%B8%8F-1c4596721e9f

### typescript
* https://github.com/eslint/typescript-eslint-parser
`yarn add -D typescript-eslint-parser eslint-plugin-typescript`

### intégration avec prettier
`yarn add -D eslint-plugin-prettier`
