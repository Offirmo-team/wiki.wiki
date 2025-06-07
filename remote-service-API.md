Voir aussi [[appli web]], [[node.js]], [[serveur]]...

Voir -> [[REST]], [[GraphQL]]


## Introduction
history of API https://blog.postman.com/intro-to-apis-history-of-apis/


## Sécurité
* tokens
* DoS : rate limit ?
* Authorization = type of business logic that describes whether a given user/session/context has permission to perform an action or see a piece of data. For example: “Only authors can see their drafts”
* authorization model: APIs may be called:
  * directly by users
  * or by a first or third party app on behalf of the user
* The authentication method used in a request determines what scopes, grants, and permissions have to be checked to ensure access controls to UGC are adequately enforced.


## Design

Type
* http
* websocket https://meta.stackexchange.com/questions/218343/how-do-the-stack-exchange-websockets-work-what-are-all-the-options-you-can-send

Methods
* framework " Focused design documents for flexible API development" https://google.aip.dev/
* "method for lean api development" https://www.apiopscycles.com/

Best practices
* +++ from GraphQL
  * https://graphql.org/learn/thinking-in-graphs/
* consider GraphQL
* consider BFFE "how client use data" (high level) vs "how the system stores it" (low level)


Important points:
1. Business model: Use API Canvases. Find the right value proposition to your API. Define impact to business model.
2. Lean Architecture: Follow the Minimum Viable API Architecture process
3. Build API: Prototype, build or scale depending on what architecture phase you are on.
4. Audit your API: Use the checklists to verify your API meets style, API management and security needs.
5. Publish the API
6. Mind the Developer Experience: Support and build developer community
7. Measure business and technical KPIs to reach goals
8. Learn from the results and improve your API and the process. Or learn the method for first time.

Important concepts
* naming "Naming things is a hard but important part of building intuitive APIs" good practices https://graphql.org/learn/thinking-in-graphs/#shared-language
* versioning? (see GraphQl)
* "request naming": "endpoints receive requests for which we cannot easily track down an owner. This is problematic for understanding who and what is consuming these endpoints" -> return an error if no name
* response shape
* resilience to errors: https://graphql.org/learn/best-practices/#nullability
* pagination: https://graphql.org/learn/pagination/ also relay's "connections" https://relay.dev/docs/guides/graphql-server-specification/#connections
* indirection: value + meta (ex. cursor)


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
* request tracing id
* caller id = which service is doing this call? important for the service provider to handle deprecations

Réponse
* ++ https://shazow.net/posts/how-i-design-json-api-responses/
* ++ https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design
* https://graphql.org/learn/serving-over-http/#response

* status code
  * https://benramsey.com/blog/2008/04/http-status-201-created-vs-202-accepted/



See [[swagger]]
* Versionnage: https://stripe.com/blog/api-versioning
```
Supporting a versioned API - Shopify
An example of a simple form and amazing content.

A long intro to a domain modelling issue at Shopify, a changed business requirement turned into an API maintenance hell

Two code paths 

Without supporting it Shopify’s customers (vendors) would lose business, in turn Shopify would lose

Notifications in app, deprecation etc, did not work so well

Trust is not true/false, it’s a gradient, like a battery. 

Put in place a system for versioning. But not just a simple v1, v2, … 

Quarterly releases (2020-04, 2020-07, …), supported for 12 months (creates a 9 months window to migrate)

Unstable version of API available for testing

Strong bidirectional communication - Live coding on Twitch, live API health dashboards, API available for testing, deprecation headers 
```
* https://github.com/redux-utilities/flux-standard-action
* rpc
  * (--- status code redondant) https://www.jsonrpc.org/specification
  * gRPC
* ++ outil https://insomnia.rest/products/designer/

### Mime Types
http://tools.ietf.org/html/rfc6838

### status codes
+++ https://graphql.org/learn/serving-over-http/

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

* ++ JSON-pure https://mmikowski.github.io/the_lie/
  * https://mmikowski.github.io/json-pure/

* Microsoft https://github.com/microsoft/api-guidelines/blob/vNext/graph/Guidelines-deprecated.md
  * https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md
  * https://github.com/microsoft/api-guidelines/blob/vNext/graph/GuidelinesGraph.md
