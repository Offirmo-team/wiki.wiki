Voir aussi [[javascript]]

## Introduction
https://babeljs.io/

* http://jamesknelson.com/the-six-things-you-need-to-know-about-babel-6/
* http://jamesknelson.com/using-es6-in-the-browser-with-babel-6-and-webpack/


## Utilisation

```bash
yarn add -D babel-cli babel-preset-env babel-preset-stage-0
```
* babelrc: https://babeljs.io/docs/en/babelrc.html

### ne pas l'utiliser ?
neded ?
* http://node.green/
* http://kangax.github.io/compat-table/es6/#ff-shorthand-methods-note

### preset-env
Config preset-env = browserlist
* https://jamie.build/last-2-versions
* http://browserl.ist/?q=last+2+Firefox+versions 
* https://github.com/browserslist/browserslist#queries

simple config: `.babelrc`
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


advanced config: `.babelrc`
```
{
  "env": {
    "development": {
      "plugins": [
        "transform-flow-strip-types",
        "transform-class-properties"
      ],
      "presets": [
        [
          "env",
          {
            "targets": {
              "browsers": [
                "last 2 Chrome versions",
                "last 2 Firefox versions"
              ]
            }
          }
        ],
        "stage-3",
        "flow"
      ]
    }
  },
  "production": {
    "plugins": [
      "transform-flow-strip-types",
      "transform-class-properties"
    ],
    "presets": [
      ["env", { "modules": false }],
      "stage-3",
      "flow"
    ]
  }
}
```