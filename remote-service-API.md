Voir aussi [[appli web]], [[node.js]], [[serveur]]...

Voir -> [[REST]], [[GraphQL]]


## Introduction
...


## Sécurité
* tokens
* DoS : rate limit ?
* ...


## Interface

### Elements
* https://jsonapi.org/
* https://graphql.org/learn/thinking-in-graphs/

Requête
* url
  * domain .example, .invalid, .localhost, .test  https://en.wikipedia.org/wiki/.test
  * query params
    * cache busting?
    * https://jsonapi.org/format/#fetching-sparse-fieldsets
* method
  * https://benramsey.com/blog/2009/11/post-vs-put/
  * https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods
* header?
  * media type?
* body

Réponse
* ++ https://shazow.net/posts/how-i-design-json-api-responses/
* ++ https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design
* https://graphql.org/learn/serving-over-http/#response

* status code
  * https://benramsey.com/blog/2008/04/http-status-201-created-vs-202-accepted/


See [[swagger]]
* Versionnage: https://stripe.com/blog/api-versioning
* https://github.com/redux-utilities/flux-standard-action
* rpc
  * (--- status code redondant) https://www.jsonrpc.org/specification
  * gRPC
* ++ outil https://insomnia.rest/products/designer/

### Mime Types
http://tools.ietf.org/html/rfc6838

### status codes
* +++ http://racksburg.com/choosing-an-http-status-code/
  * "a convention is being established among widely used APIs" https://gist.github.com/vkostyukov/32c84c0c01789425c29a
* officiel
  * http://tools.ietf.org/html/rfc7231#section-6
  * http://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml
  


## Conception
Voir aussi [[design patterns]]
* API first
* ...

### Open API / swagger
Voir [[swagger]]


## à trier
* https://medium.com/@scbarrus/graphql-is-the-king-long-live-the-king-r-i-p-rest-cf04ce38f6c
* https://konghq.com/ kong API proxy