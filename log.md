Voir aussi [[serveur]].

## introduction

https://blog.codeship.com/an-overview-of-the-logging-ecosystem-in-2017/

### justification
(reprise conférence)
Sans
* ça ne marche pas, faut que j’aille voir les logs du serveur
* sur quel serveur je me connecte ?
* je n’ai pas de compte sur le serveur !
* ils sont où les logs déjà ? apache, php-fpm ou rosae ?
* ça marche comment grep ?
* aaahhh ! le log est sur plusieurs lignes…
⇒ perte de temps et pas content
Avec
* endroit unique pour visualiser mes logs
* endroit unique pour rechercher
* endroit unique pour corréler
* endroit unique pour surveiller
⇒ réactif et content


## À trier
"Observabilité" http://dshaw.github.io/2012-10-realtimeconf/#/12/
* *"Not logging, or severely limiting logging, is a ridiculous premature optimization."*
* health/status endpoint http://dshaw.github.io/2012-10-realtimeconf/#/7


* cronolog (pas conseillé, intégré à rsyslog) http://cronolog.org/
* rsyslog (client + serveur)
  * bonne prez en page d'accueil http://www.rsyslog.com/
  * http://www.it-connect.fr/centralisez-vos-logs-avec-rsyslog/

Voir aussi DTrace https://en.wikipedia.org/wiki/DTrace

http://linuxfr.org/news/gestion-des-logs-avec-logstash-elasticsearch-kibana

outils :
* https://www.loggly.com/plans-and-pricing/
* https://labs.omniti.com/labs/reconnoiter


* https://segment.io/blog/2014-02-21-distributed-logging-infrastructure-with-yal/
* The Syslog Protocol https://tools.ietf.org/html/rfc5424