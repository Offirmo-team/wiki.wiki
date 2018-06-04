Voir aussi [[javascript]]

## Introduction
https://babeljs.io/

* http://jamesknelson.com/the-six-things-you-need-to-know-about-babel-6/
* http://jamesknelson.com/using-es6-in-the-browser-with-babel-6-and-webpack/


## Utilisation

### ne pas l'utiliser ?
neded ?
* http://node.green/
* http://kangax.github.io/compat-table/es6/#ff-shorthand-methods-note

### preset-env
```bash
npm add -D babel-preset-env babel-preset-stage-0
```
Config preset-env = browserlist
* https://jamie.build/last-2-versions
* http://browserl.ist/?q=last+2+Firefox+versions 
* https://github.com/browserslist/browserslist#queries

final config: `.babelrc`
```
{
  "presets": [
    [
      "env",
      {
        "targets": {
          "browsers": [
            ">1%",
            "not ie 11"
          ]
        }
      }
    ],
    "stage-0"
  ]
}
```