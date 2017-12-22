(arrivée sur cette page depuis [[Installation d'un serveur unix]])

xxx ***PÉRIMÉ*** xxx --> utiliser [[Vagrant]]

### Création
* Créer une machine virtuelle avec les caractéristiques suivantes :
  * *Name* : au moins "Ubuntu" puis au choix, du genre "*Ubuntu Server 12.04 dev*"
  * *Guest Operating System* : Linux/Ubuntu (séléctionné automatiquement si le nom de la machine contient "ubuntu")
  * *Memory* :
    * Pas besoin d'énormément de mémoire sous linux. Perso, en utilisation usuelle, consommation de ~200Mo. À titre d'exemple, les instances amazon micro ont 613 Mo.
    * Donc je propose un minimum de 768Mo.
    * ***Mais*** si vous comptez faire de grosses compilations (compil gcc) ou lancer eclipse, mettre plus. Je propose **3072Mo**, si votre machine a la RAM.
  * *Hard drive* -> "Create a virtual hard drive now", puis :
    * *Hard drive file type* -> laisser défaut (VDI).
    * *Storage on physical hard drive* -> dynamically allocated
    * *File location and size* -> perso, après 3 mois d'utilisation serveur, usage 6.3 Go. Puis j'ai été limité quand j'ai commencé à compiler gcc. Alors comme de toute façon la taille n'est réellement prise qu'une fois occupée, ne pas hésiter à mettre plus. Donc mettre gros (**60Go**) et OK.
* Retoucher les réglages de la machine virtuelle avant de la lancer pour la première fois :
  * *Système*
    * *carte mère* : activer les IO-APIC et désactiver le périphérique de pointage (vu que notre serveur sera headless)
    * *Processor* : Nombre de processeurs : au moins 2 si c'est supporté. Attention, droit à un seul si pas capacité VT-x
  * *Storage* -> faire pointer le lecteur CD vers le CD ubuntu serveur préalablement téléchargé
  * *Son* -> désactivé
  * *Network Adapter* -> Mettre carte 1 en "réseau privé hôte" ("host only") puis autant d'autres autres en "accès par pont" ("bridged") que vous avez d'interfaces réelles utilisées pour accéder à internet
  * divers à trier : *USB Controller*
    * C'est une machine serveur, sans interface graphique. Donc pas besoin de souris, inutile de lui donner accès à l'USB de la machine hôte
* Derniers réglages ! Autoriser l'ordinateur hôte à être un "bridge" dans votre firewall si nécessaire. C'est indispensable pour qu'une machine virtuelle puisse accéder au réseau (eu le cas avec VIPRE notamment)
* Démarrer la machine virtuelle.

(suite ici : [[Installation d'Ubuntu 12.04 pour une machine virtuelle]] ou bien retourner à [[Installation d'un serveur unix]])

## Voir aussi
* http://algo-java.numeriques.net/ubuntu/73/installer-ubuntu-dans-virtualbox-sur-windows/