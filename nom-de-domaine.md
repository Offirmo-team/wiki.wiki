Voir aussi [[hébergement]]


## Concept

* **name** = generic
  * **hostname**
  * local vs global
* **top level** domain (TLD) https://en.wikipedia.org/wiki/Top-level_domain
  * = SINGLE terminal segment, ex. `.fr` https://en.wikipedia.org/wiki/List_of_Internet_top-level_domains
  * **effective* top-level domain* (eTLD) (public suffix list) https://developer.mozilla.org/en-US/docs/Glossary/eTLD
    * eTLD+1 means an eTLD plus the next part of the domain name = all domains under each of these domains belong to the same organization
* **suffix** = terminal section which MAY have several segments, ex `.com.au` https://publicsuffix.org/
* **apex** domain vs. "www **subdomain variant**" ([ref](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain-and-the-www-subdomain-variant))
  * Setting up a www subdomain alongside an apex domain is recommended for HTTPS secured websites
* i18n https://en.wikipedia.org/wiki/Internationalized_domain_name
* fully qualified = exist on the internet, not just locally / sub network (see more below)
* IP https://en.wikipedia.org/wiki/Regional_Internet_registry
* DNS
  * records https://www.cloudflare.com/en-gb/learning/dns/dns-records/
* **marginal** = not `.com` https://paulgraham.com/name.html


## TOSORT

### choix registrar
* AWS
* OVH
* http://www.registrarowl.com/
* prix http://www.registrarowl.com/report_registrar_price_comparison.php?filter_selected=1&fltr_ctry=&fltr_ctype=1
* sécurité http://ejohn.org/blog/low-cost-com-domains-with-whois-privacy/

### choix extension
* prix AWS https://d32ze2gidvkk54.cloudfront.net/Amazon_Route_53_Domain_Registration_Pricing_20140731.pdf
  * moins chers = .link .click
* ATTENTION à la qualité du registrar
  * ex. pas de .io https://en.wikipedia.org/wiki/.io "In the post-incident review  we discovered that the .io TLD has a pretty poor record of reliability - historically they've had about one major fault each year."

### outils
* whois https://who.is/whois/  or https://www.ovhcloud.com/fr/domains/whois/
* dig
* https://zonemaster.net/en/run-test
* DNS
  * https://www.zonemaster.net/domain_check
  * https://www.ultratools.com/tools/dnsLookupResult
  * http://mxtoolbox.com/SuperTool.aspx
  * http://www.dnsstuff.com/tools


## cycle de vie
* table http://wiki.lws-hosting.com/doku.php/delais_de_destruction_de_domaines

### rédemption
https://www.ovh.com/fr/g1373.mutualise_guide_sortir_mon_domaine_de_redemption_ou_de_quarantaine


### fully qualified domain name
Déjà, comprendre ce que c'est.

Usuellement, une machine a un nom, par exemple "ubuntuserver". Ce nom est suffisant pour la reconnaître en local, mais pas depuis l'extérieur. On s'attend plutôt à un sous-domaine d'un domaine DNS reconnu, comme *ubuntuserver.domain.com*. Le moyen de trouver la machine (IP) à partir de ce nom est le protocole [[DNS]]. Plus de détails ici : http://www.linfo.org/fqdn.html

Pour commencer, essayer de voir votre fqdn :
```bash
hostname
hostname --short
hostname --domain
hostname --fqdn
cat /etc/hostname
cat /etc/resolv.conf
```
S'il est déjà bon, OK. C'est habituellement le cas sur des machines du cloud [[AWS]]

Sinon, il faut :
1. obtenir un nom unique
1. le mettre

Sur une machine locale non accessible depuis l'extérieur, n'importe que nom fera l'affaire. Je choisit de postfixer en *.local*. Idéalement avec une indication sur la machine et le propriétaire : *ubuntuserver.vm.local*

La méthode pour le mettre fait débat http://linux.about.com/od/lna_guide/a/gdelna43.htm J'ai trouvé ça :
* http://ubuntuforums.org/showthread.php?t=204360
* http://www.leafnode.org/doc_en/README-FQDN.html
* http://www.linuxquestions.org/questions/slackware-14/hostname-fqdn-etc-hosts-setup-302189/

Donc, aussi incohérent que cela paraisse, il faut juste changer le fichier */etc/hosts* et y ajouter une ligne comme celle-ci :
```bash
mon.i.p.fixe   ubuntuserver.vm.local ubuntuserver
```

Si d'autres machines du réseau doivent pouvoir utiliser ce nom, il faudra modifier leur *hosts* également.

Je ne comprends pas comment ça marche, car par exemple les instances amazon ont un fqdn sans qu'il apparaisse dans /etc/hosts... Comment le mettent-ils ?