Technos serveur. Voir aussi [[serverless]], [[log]], [[API web]], [[REST]], [[GraphQL]], [[http]], [[node.js]], [[express]], [[docker]], [[virtualisation]], [[base de données]]...

## Introduction
...


## [[Sécurité]]
https://hynek.me/articles/hardening-your-web-servers-ssl-ciphers/
* levels https://www.atlassian.com/trust/security/security-severity-levels


## robustesse
* +++ SRE https://landing.google.com/sre/sre-book/chapters/introduction/
* concepts
  * +++ service tiers https://thenewstack.io/how-service-tiers-can-help-to-avoid-microservices-disasters/
  * +++ incident severity
    * 0 major Crisis incident with maximum impact
    * 1 major Critical incident with very high impact
    * 2 major Major incident with significant impact
    * 3 minor Minor incident with low impact


## Conception / system design
* +++++ https://lethain.com/distributed-systems-vocabulary/
* 2019 https://stackoverflow.blog/2019/08/06/how-stack-overflow-caches-apps-for-a-multi-tenant-architecture/
* 2019 https://msrc-blog.microsoft.com/2019/07/18/we-need-a-safer-systems-programming-language/
* server-less http://hecodes.com/2016/09/building-serverless-mesh-processing-microservice-node-js/
* http://highscalability.com/blog/2015/11/9/a-360-degree-view-of-the-entire-netflix-stack.html
* architecture en général https://plus.google.com/+RipRowan/posts/eVeouesvaVX


#### C10K / C1M / C1Mavail
* http://www.kegel.com/c10k.html#top
* http://bulk.fefe.de/scalable-networking.pdf
* `The C10k problem is so last century` http://googlecloudplatform.blogspot.fr/2013/11/compute-engine-load-balancing-hits-1-million-requests-per-second.html
* `Serving 1 million requests per second isn’t really that exciting. In fact, it’s really so very 2013` http://blog.kubernetes.io/2015/11/one-million-requests-per-second-dependable-and-dynamic-distributed-systems-at-scale.html
* +++ https://medium.com/swlh/scaling-on-the-cheap-933e46944886

### micro-services
Voir [[design patterns#microservices]], [[docker]]

* Service discovery: https://stripe.com/blog/service-discovery-at-stripe
* feedback https://thenewstack.io/airbnbs-10-takeaways-moving-microservices/


### API

#### REST
voir [[REST]]

#### relay / graphQL
* https://facebook.github.io/react/blog/2015/02/20/introducing-relay-and-graphql.html
* https://code-cartoons.com/a-cartoon-intro-to-facebook-s-relay-part-1-3ec1a127bca5#.cizeiwkp7


## Déploiement (à chaud !)
TODO

* http://stackoverflow.com/questions/22050483/continuous-hot-deployment-of-an-angular-web-app
* http://stackoverflow.com/questions/389169/best-practices-for-api-versioning


## Lancement

* mon https://github.com/visionmedia/mon


## Logs / métriques
Voir page dédiée [[log]]


## Outils
* [[nginx]]
* harp http://dailyjs.com/2013/10/07/harp/
* SPA SEO http://prerender.io/
* CORS https://github.com/jpillora/xdomain
* memcached https://redditblog.com/2017/1/17/caching-at-reddit/


## Persistance
* BD : Voir [[Base de donnée]]
* FS :
  * https://github.com/grantcarthew/node-scalable-blob-store


## Provisioning / Packaging / Virtualisation
* http://en.wikipedia.org/wiki/Provisioning#Server_provisioning

Voir [[docker]], [[Vagrant]], [[VirtualBox]]...


## Surveillance
* http://blog.scalyr.com/2013/06/18/good-news-your-monitoring-is-all-wrong/
* http://blog.scalyr.com/2014/08/99-99-uptime-9-5-schedule/



## Optimisation
https://capnproto.org/



## Expérience

### Modèles de sites à fort traffic
* Stack Overflow http://highscalability.com/blog/2014/7/21/stackoverflow-update-560m-pageviews-a-month-25-servers-and-i.html
* Linkedin http://venturebeat.com/2011/08/16/linkedin-node/
* http://gotocon.com/dl/goto-aar-2014/slides/MartyWeiner_ScalingPinterest.pdf

### Fails


* https://www.facebook.com/notes/facebook-engineering/more-details-on-todays-outage/431441338919/
* 2014 http://www.joyent.com/blog/postmortem-for-outage-of-us-east-1-may-27-2014
* +++ http://nowiknow.com/null-is-void/
* https://github.com/blog/1364-downtime-last-saturday
* https://github.com/blog/744-today-s-outage
* http://techcrunch.com/2012/09/14/github-explains-this-weeks-outage-and-poor-performance/
* http://www.thewhir.com/web-hosting-news/hackers-breach-github-database-to-expose-demonstrate-flaw-in-ruby-on-rails
* https://github.com/blog/1759-dns-outage-post-mortem
Twitter
* perfs http://www.wired.com/wiredenterprise/2013/09/the-second-coming-of-java/
* 2013 Illiad https://www.fasterize.com/fr/blog/post-mortem-suite-a-lindisponibilite-dilliad-le/ http://forum.online.net/index.php?/topic/3332-incident-coupure-salle-103-rapport-dincident/
* 2012/12/24 AWS script
  * https://aws.amazon.com/fr/message/680587/
  * https://netflixtechblog.com/a-closer-look-at-the-christmas-eve-outage-d7b409a529ee
* http://www.paritynews.com/2012/10/13/432/oracle-website-down-says-hello-world/
* 2012/02/29 Azure leap day
  * https://azure.microsoft.com/en-us/blog/summary-of-windows-azure-service-disruption-on-feb-29th-2012/
  * http://highscalability.com/blog/2012/3/14/the-azure-outage-time-is-a-spof-leap-day-doubly-so.html
Autres
* http://www.browserstack.com/attack-and-downtime-on-9-November
Le Monde attentats de Belgique
```
Salut «chef»,

Concernant l'incident du 22/03, nous n'aurions pas dû faire l'intervention ce jour-là. C'est une erreur de notre part et j'en assume la responsabilité. Nous avions justement refusé d'effectuer une modification DNS demandée par sysres plus tôt le matin en raison de la forte actu. Pourquoi alors faire cette intervention ? Peut-être parce qu'elle nous semblait vraiment sans risque : débrancher et rebrancher un équipement déjà éteint (pas de bouton on/off) et qui ne joue aucun rôle dans le fonctionnement normal de la plateforme. Malheureusement, le technicien qui a effectué cette inter s'est trompé de câble électrique ! Cette erreur humaine aurait pu se produire la veille comme le lendemain. Ca nous servira de leçon : prendre en compte le facteur humain dans nos métiers informatiques.
```


## à trier
### Paas
* http://programminggems.wordpress.com/2013/08/29/creating-a-micro-cloud-foundry-on-amazons-ec2/
* https://github.com/dotcloud/hipache