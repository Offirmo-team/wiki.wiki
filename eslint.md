Voir aussi [[javascript]], [[jshint]]

## Introduction
https://eslint.org/

## Utilisation

### options
liste des options https://eslint.org/docs/rules/

### désactivations locales

Comment outrepasser (seulement quand c'est vraiment légitime !) certains messages :
https://github.com/eslint/eslint/issues/6903 https://stackoverflow.com/questions/27732209/turning-off-eslint-rule-for-a-specific-line


```javascript

/* eslint disable-next-line */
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