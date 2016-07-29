Voir aussi [[node.js]]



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


## frameworks
* http://flatironjs.org + http://blog.nodejitsu.com/writing-cli-apps-with-flatiron