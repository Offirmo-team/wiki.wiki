Voir aussi [[javascript]], [[eslint]]

## Introduction
http://www.jshint.com/

https://jslinterrors.com/


## Utilisation

### options
liste des options http://www.jshint.com/docs/options/

### désactivations locales

Comment outrepasser (seulement quand c'est vraiment légitime !) certains messages jshint :
http://jshint.com/docs/#inline-configuration

* *This function has too many statements.*
```javascript
/* jshint maxstatements:4 */
```
* *too many params*
```javascript
/* jshint maxparams:3 */
```
* *This function's cyclomatic complexity is too high*
```javascript
/* jshint maxcomplexity:15 */
```
* global vars
```javascript
/* global CKEDITOR:false */         <-- read-only var (default)
/* global CKEDITOR_BASEPATH:true */ <-- read-write
```
* *Do not use 'new' for side effects*
```javascript
/* jshint nonew: false */
```
* *Identifier 'x_y' is not in camel case
```javascript
/*jshint camelcase: false */
```

Si rien d'autre possible :

```javascript
... Code here will be linted with JSHint.
/* jshint ignore:start */
... Code here will be ignored by JSHint.
/* jshint ignore:end */
...
```

```javascript
...; // jshint ignore:line