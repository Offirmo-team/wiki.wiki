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