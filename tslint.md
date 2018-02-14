Voir aussi [[TypeScript]], [[javascript]], [[eslint]]

## Introduction

Officiel
* https://palantir.github.io/tslint/


## Utilisation

### options
liste des options https://palantir.github.io/tslint/rules/

### désactivations locales
https://palantir.github.io/tslint/usage/rule-flags/
```typescript

    /* tslint:disable */ - Disable all rules for the rest of the file
    /* tslint:enable */ - Enable all rules for the rest of the file
    /* tslint:disable:rule1 rule2 rule3... */ - Disable the listed rules for the rest of the file
    /* tslint:enable:rule1 rule2 rule3... */ - Enable the listed rules for the rest of the file
    // tslint:disable-next-line - Disables all rules for the following line
    someCode(); // tslint:disable-line - Disables all rules for the current line
    // tslint:disable-next-line:rule1 rule2 rule3... - Disables the listed rules for the next line
    etc.
```