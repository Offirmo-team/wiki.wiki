Successeur du [[XML]]. Voir aussi [[YAML]], [TOML](https://github.com/toml-lang/toml).

http://www.json.org/ + in JavaScript https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON

## Introduction

Is it a subset?
* http://timelessrepo.com/json-isnt-a-javascript-subset

Complements
- array "better than CSV" https://jsonlines.org/

Alternatives
- relaxed versions:
  - JSON5 "for humans" https://json5.org/
  - superjson 
  - https://github.com/timjansen/hanson
  - http://hjson.org/ JS: https://github.com/hjson/hjson-js
  - with comments https://www.npmjs.com/package/jsonc-parser
  - [[YAML]]
- http://msgpack.org/index.html "It's like JSON. but fast and small."


## Utilisation / manipulation

### bash
https://stedolan.github.io/jq/

### javascript
* `require(...)`
* load-json-file
* write-json-file
* "Normalizes nested JSON according to a schema" https://github.com/paularmstrong/normalizr

#### in scripts
https://github.com/antonmedv/fx
```
  "scripts": {
    "update:version": "cat package.json | fx 'x => {return {VERSION: x.version, BUILD_DATE: new Date()}}' > src/version.json"
  },
```
### C++
* Choix :
  * http://stackoverflow.com/questions/245973/whats-the-best-c-json-parser
  * http://www.lijoantony.com/?p=5
* http://code.google.com/p/rapidjson/
* http://sourceforge.net/projects/libjson/


## Avancé

### JSONP
JSON with padding http://en.wikipedia.org/wiki/JSONP

### JWT JSON Web Token
https://jwt.io/

### JSON-schema
Intro
* https://bugventure.github.io/jsen/json-schema
* https://cswr.github.io/JsonSchema/
* https://jsonschema.net/
 * ++ editor https://jsonschema.net/#/editor

Spec
* http://json-schema.org/
* http://json-schema.org/documentation.html
* http://json-schema.org/latest/json-schema-core.html#anchor8

Store
* http://schemastore.org/json/
  * GitHub https://github.com/SchemaStore/schemastore

misc
* generation depuis TypeScript https://github.com/marionebl/ts-transform-json-schema
* http://swagger.io/specification/#schemaObject
* https://tools.ietf.org/html/draft-zyp-json-schema-03

JSON Schema defines seven primitive types for JSON values:
* array
* boolean
* integer
* number Any JSON number. Number includes integer. 
* null
* object
* string

Example :
```json
{
	"title": "Example Schema",
	"type": "object",
	"properties": {
		"firstName": {
			"type": "string"
		},
		"lastName": {
			"type": "string"
		},
        "username": {
            "type": "string",
            "minLength": 5,
            "invalidMessage": "Invalid username",
            "requiredMessage": "Username is required"
        },
		"age": {
			"description": "Age in years",
			"type": "integer",
			"minimum": 0
		},
        "foo": { "default": "bar" },
        "arr": {
            "default": [],
            "items": [
                { "default": 1 },
                { "default": 1 },
                { "default": 2 }
            ]
        }
	},
	"required": ["firstName", "lastName"]
}
```

#### libs
* js https://github.com/bugventure/jsen


### Extensions
+++ http://azimi.me/2015/07/16/split-swagger-into-smaller-files.html

Exemple javascript de résolution complète :
```js
var resolve = require('json-refs').resolveRefs;
var YAML = require('js-yaml');
var fs = require('fs');

var root = YAML.load(fs.readFileSync('index.yaml').toString());
var options = {
  processContent: function (content) {
    return YAML.load(content);
  }
};
resolve(root, options).then(function (results) {
  console.log(YAML.dump(results.resolved));
});
```

#### JSON reference
https://tools.ietf.org/html/draft-pbryan-zyp-json-ref-03

`"$ref": "http://example.com/foo.json"`

#### JSON pointer
https://tools.ietf.org/html/rfc6901

`"$ref": "#/info"`

### logic / functions
* http://jsonlogic.com/ "Build complex rules, serialize them as JSON, share them between front-end and back-end"
* http://daily-javascript.com/articles/ljson/ "JSON extended with pure functions"
