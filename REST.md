Voir aussi [[serveur]], [[GraphQL]], [[API web]], [[http]], [[appli web]]


## Introduction
* https://medium.freecodecamp.org/rest-apis-are-rest-in-peace-apis-long-live-graphql-d412e559d8e4
* http://fr.slideshare.net/guilhermecaelum/rest-in-practice

À comparer avec RPC https://grpc.io/blog/state-of-grpc-web


## Sécurité
* SSRF!
 * may want to use PUT?
* https://blog.restcase.com/top-7-rest-api-security-threats/


## Utilisation
http://blog.mashape.com/post/67677513542/30-ways-to-make-rest-calls-in-node-js-php-python

### champs
Pas de standard, voir cas réel:
![cas réel](https://user-images.githubusercontent.com/603503/41331702-ab41197e-6f1d-11e8-8e0c-79354d2c2fd0.png)


## Conception
* 2019 https://dev.to/moesif/rest-api-design-best-practices-for-parameters-and-query-string-usage-31l6
* pragmatic REST http://www.slideshare.net/apigee/rest-design-webinar
* expérience heroku https://github.com/interagent/http-api-design
  * gitbook https://geemus.gitbooks.io/http-api-design/content/en/
* http://restalk-patterns.org/


## Normes
swagger
* https://helloreverb.com/developers/swagger
* https://github.com/wordnik/swagger-spec


## fonctionnement

```javascript
GET
POST
PUT
DELETE
```


## documentation
http://devo.ps/blog/why-we-dropped-iodocs-and-swagger/


## HATEOAS
**H**ypermedia **a**s **t**he **E**ngine **o**f **A**pplication **S**tate

http://en.wikipedia.org/wiki/HATEOAS

### Introduction
* Brillante présentation : http://fr.slideshare.net/d0nn9n/jimwebber-rest ([http://fr.slideshare.net/adorepump/hateoas-the-confusing-bit-from-rest ancienne version])
* http://blogs.gartner.com/nick_gall/2009/06/02/epiphany-replace-hateoas-with-hypermedia-describes-protocols/
* http://stackoverflow.com/questions/1139095/actual-examples-for-hateoas-rest-architecture
* http://www.theoryinpractice.net/post/14843929966/practical-hateoas-pimping-geekzone-part-1


## Outils
* https://insomnia.rest/
* https://www.getpostman.com/


## à trier
* http://thereisnorightway.blogspot.co.uk/2012/05/api-example-using-rest.html
* http://stackoverflow.com/questions/5661596/do-i-need-a-content-type-for-http-get-requests
* http://fr.wikipedia.org/wiki/Type_MIME
* https://speakerdeck.com/willdurand/architecture-rest-on-ne-va-pas-se-mentir-blendwebmix