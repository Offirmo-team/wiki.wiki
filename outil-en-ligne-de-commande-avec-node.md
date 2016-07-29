Voir aussi [[node.js]]

## sécurité
* https://github.com/sindresorhus/downgrade-root

## node intégré
* `process.stdout.columns`

## frameworks
* http://flatironjs.org + http://blog.nodejitsu.com/writing-cli-apps-with-flatiron

## modules

* invoking https://github.com/sindresorhus/execa

### output
* https://github.com/sindresorhus/boxen
* https://github.com/sindresorhus/indent-string
* https://github.com/sindresorhus/cli-truncate

fancy
* Elegant terminal spinner https://github.com/sindresorhus/ora
  * https://github.com/sindresorhus/cli-spinners
* https://github.com/sindresorhus/clear-cli
* https://github.com/sindresorhus/beeper

Langage naturel
* (en) Get superb like words https://github.com/sindresorhus/superb
* (en) Get yes/no like words https://github.com/sindresorhus/yes-no-words
* (en) parse truthy/falsy https://github.com/sindresorhus/yn
* https://github.com/sindresorhus/cat-names
* https://github.com/sindresorhus/dog-names

### cycle de vie
* https://github.com/sindresorhus/first-run

conf, cache
* https://github.com/sindresorhus/env-paths

### lists
* sindresorhus curated https://github.com/sindresorhus/awesome-nodejs#command-line-apps


## Exemples
* sindre np


## à trier

http://cruft.io/posts/node-command-line-utilities/
* https://github.com/visionmedia/commander.js/
* https://github.com/Marak/colors.js
* https://github.com/chevex/yargs
* https://github.com/f/omelette
* optimist
```javascript
var argv = require('optimist')
  .usage('Usage: $0 <config-file.js> [--browserName <string>] [--browserVersion <string>]')
  .default('browserName', 'chrome')
  .default('browserVersion', 'ANY')
  .argv;
```
