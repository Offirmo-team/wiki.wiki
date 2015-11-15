Templating node/browser. Voir aussi [[Appli_web#templates]], [[FormatJS]]

http://linkedin.github.io/dustjs/ https://github.com/linkedin/dustjs/ derivé de http://akdubya.github.io/dustjs/ ?


## Introduction
Par un grand nom, bien classé niveau fonctionnalités, client + serveur

Advocacy :
* http://engineering.linkedin.com/frontend/leaving-jsps-dust-moving-linkedin-dustjs-client-side-templates
* http://engineering.linkedin.com/frontend/client-side-templating-throwdown-mustache-handlebars-dustjs-and-more
* http://blog.doctivity.io/post/31271734995/handlebars-vs-dust-for-nesting-and-reusing-javascript
* https://engineering.linkedin.com/frontend/client-side-templating-throwdown-mustache-handlebars-dustjs-and-more


## Sécurité
Attention à l'escaping et à la sanitization


## installation

### express
```javascript
var consolidated_templates = require('consolidate'); // always needed
// now require all templating engines we wish to use
var dust = require('dustjs-linkedin'); // http://dejanglozic.com/2014/01/27/dust-js-such-templating/
// config : remove whitespace suppression or it wrecks javascript
// https://github.com/linkedin/dustjs/wiki/Dust-Tutorial#controlling-whitespace-suppression
dust.optimizers.format = function(ctx, node) { return node };

app.engine('dust', consolidated_templates.dust); // .dust will be rendered with...
```


## utilisation
https://github.com/linkedin/dustjs/wiki/Dust-Tutorial

* key
```javascript
{foo}
```
* échapement
```javascript
function() {~lb} console.log('foo'); {~rb}
```
* section (répétition)
```javascript
{#names}
 <li>{name}</li>{~n}    <-- ~n est \n escaped
{/names}
```

Appeler un template enfant :
```javascript
{>head/}
{>"flowViews/flowView{flowName}" /}  <-- dynamique
```

Appeler un template parent :
* enfant : index.dust
```javascript
{>layout/}  <-- indicate which top template to use
```

```javascript
{<content}  <-- declare named block used in the top template above
  This is loaded from a partial.
{/content}
```

* parent : layout.dust
```javascript
{+content/}  <-- call named content
```

```javascript
{+content}
  (default)
{/content}
```

### escaping
* http://jimdowney.net/2013/06/10/the-many-ways-of-escaping-dust-js-filters-2
```javascript
{value}   normal escaping
{value|h} force html escaping |h
{value|j} force javascript Escaping |j
{value|u} URL Escaping  |uc, |u
{value|s} Suppress Escaping |s
   Hello {name|u} encodes with JS native encodeURI
   Hello {name|uc} encodes with JS native encodeURIComponent
   Hello {name|js} stringify JSON literal
   Hello {name|jp} parse JSON string to object
```
Filters can be chained
```javascript
Hello {name|s|h}
```
Special characters can be escaped if you need to output them:
```javascript
{~n} – newline
{~r} –CR
{~lb} - left bracket
{~rb} - right bracket
{~s} - space