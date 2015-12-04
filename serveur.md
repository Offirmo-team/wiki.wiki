Technos serveur. Voir aussi [[log]], [[API web]], [[REST]], [[http]], [[node.js]], [[express]], [[docker]], [[virtualisation]], [[base de données]]...

## Introduction


## Sécurité
https://hynek.me/articles/hardening-your-web-servers-ssl-ciphers/


## Conception

http://highscalability.com/blog/2015/11/9/a-360-degree-view-of-the-entire-netflix-stack.html

#### C10K / C1M / C1Mavail
* http://www.kegel.com/c10k.html#top
* http://bulk.fefe.de/scalable-networking.pdf
* `The C10k problem is so last century` http://googlecloudplatform.blogspot.fr/2013/11/compute-engine-load-balancing-hits-1-million-requests-per-second.html
* `Serving 1 million requests per second isn’t really that exciting. In fact, it’s really so very 2013` http://blog.kubernetes.io/2015/11/one-million-requests-per-second-dependable-and-dynamic-distributed-systems-at-scale.html
* +++ https://medium.com/swlh/scaling-on-the-cheap-933e46944886

### micro-services
* http://www.infoq.com/research/adopting-microservice-architecture
* https://www.joyent.com/blog/how-to-dockerize-a-complete-application
* Vois aussi [[docker]]

API

* http://www.boost.org/doc/libs/1_40_0/doc/html/boost_asio/overview/core/async.html
* http://www.artima.com/articles/io_design_patterns2.html
* http://12factor.net/
* https://engineering.groupon.com/2013/misc/i-tier-dismantling-the-monoliths/

SOA / business
* http://www.tigerteam.dk/2014/soa-synchronous-communication-data-ownership-and-coupling/
* http://www.tigerteam.dk/2014/micro-services-its-not-only-the-size-that-matters-its-also-how-you-use-them-part-1/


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


## BD
Voir [[Base de donnée]]


## Provisioning / Packaging / Virtualisation
* http://en.wikipedia.org/wiki/Provisioning#Server_provisioning

Voir [[docker]], [[Vagrant]], [[VirtualBox]]...


## Surveillance
* http://blog.scalyr.com/2013/06/18/good-news-your-monitoring-is-all-wrong/
* http://blog.scalyr.com/2014/08/99-99-uptime-9-5-schedule/


## Expérience

### Modèles de sites à fort traffic
* Stack Overflow http://highscalability.com/blog/2014/7/21/stackoverflow-update-560m-pageviews-a-month-25-servers-and-i.html
* Linkedin http://venturebeat.com/2011/08/16/linkedin-node/

### Fails

Joyent
* http://www.joyent.com/blog/postmortem-for-outage-of-us-east-1-may-27-2014
[[AWS]]
* https://aws.amazon.com/fr/message/680587/
[[github]]
* https://github.com/blog/1364-downtime-last-saturday
* https://github.com/blog/744-today-s-outage
* http://techcrunch.com/2012/09/14/github-explains-this-weeks-outage-and-poor-performance/
* http://www.thewhir.com/web-hosting-news/hackers-breach-github-database-to-expose-demonstrate-flaw-in-ruby-on-rails
* https://github.com/blog/1759-dns-outage-post-mortem
Twitter
* perfs http://www.wired.com/wiredenterprise/2013/09/the-second-coming-of-java/
Illiad
* http://blog.fasterize.com/post/54606045182/post-mortem-suite-a-lindisponibilite-dilliad-le http://forum.online.net/index.php?/topic/3332-incident-coupure-salle-103-rapport-dincident/
Oracle
* http://www.paritynews.com/2012/10/13/432/oracle-website-down-says-hello-world/
Azure
* http://blog.scalyr.com/2012/03/13/the-azure-outage-time-is-a-spof-leap-day-doubly-so/
* http://blogs.msdn.com/b/windowsazure/archive/2012/03/09/summary-of-windows-azure-service-disruption-on-feb-29th-2012.aspx
Autres
* http://www.browserstack.com/attack-and-downtime-on-9-November


## à trier
### Paas
* http://programminggems.wordpress.com/2013/08/29/creating-a-micro-cloud-foundry-on-amazons-ec2/
* https://github.com/dotcloud/hipache