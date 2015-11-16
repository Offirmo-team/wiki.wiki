(arrivée sur cette page depuis [[Installation d'un serveur unix]])

## Installation du système
C'est le premier boot. Attention à ne pas se tromper.
* Le menu de choix de langue s'affiche.
  * Inutile de tenter F2, F3, F4... ils sont indisponibles tant qu'on n'a pas choisi une langue. Choisir la langue que vous voulez puis [entrée], elle sera redemandée avant l'install de toute façon. On prend "English" pour une compatibilité maximale et éviter des problèmes liés à l'internationalisation.
  * taper F4 : choisir "Install a minimal virtual machine" (ben oui)
  * autres Fs : Le clavier sera redemandé par la suite, et on n'a pas encore besoin de taper de toute manière.
  * [Entrée] c'est parti...
* Langue : English (pour éviter les problèmes d'internationalisation)
* location : France (pour le décalage horaire)
* locale : Ubuntu ne connait pas l'Anglais en France. On choisit en_US.UTF8 comme suggéré
* clavier : détection auto ou choix manuel (seule possibilité si french bépo ergonomique)
* ensuite il y a une phase d'install...
* Interface principale : là, il faut choisir parmi les interfaces données à la machine une interface qui se connecte à internet. Normalement, c'est l'une des "bridged", qui doit se connecter au réseau correctement si tout va bien.
* Host name : ubuntuserverX
* Il y a alors demande de nom d'utilisateur :
  * J'ai choisi : Real/full name "Offirmo"
    * username : offirmo
    * password : oooo (oui, le mot de passe est faible, l'installateur l'indique)
* chiffrer le disque ? Non, c'est une machine virtuelle : On chiffrera le disque *réel* si ce niveau de sécurité est nécessaire.
* Suivre les instructions jusqu'à "partition disk". Rien de bien sorcier.
* Partition disk : ça devient un peu plus subtil
  * Choisir "disque entier avec LVM". [[LVM]] c'est bien.
  * Choix de la quantité d'espace à utiliser : ben max, puisqu'on sait très bien ce qu'on fait.
  * toujours répondre oui / max, valider le partitionnement standard
* ensuite il y a une phase d'install...
* Mises à jour : À un moment, plusieurs choix sont offerts : pas de majs auto / Majs autos et Landscape. Je serai partisan d'accepter les majs auto, quitte à en désactiver certaines par la suite. Landscape n'est pas utile pour une seule machine. https://help.ubuntu.com/10.04/serverguide/C/automatic-updates.html
* Software selection : on veut tout faire manuellement, on ne coche donc rien et rien n'est installé pour le moment.
Et voilà, fini ! On peut maintenant redémarrer (pas besoin de "retirer" le CD), se loguer et tester le réseau avec
```bash
ping www.google.com
```
Je recommande ensuite d'éteindre la machine virtuelle (sudo halt) et de faire un snapshot, au cas où.

(retourner à [[Installation d'un serveur unix]])