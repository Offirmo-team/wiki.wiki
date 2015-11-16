(arrivée sur cette page depuis [[Installation d'un serveur unix]])

## vmware tools
Les [[vmware tools]] sont impossibles à installer sur les distribs récentes.

Dans notre cas, on va utiliser les [[open-vm-tools]] maintenus par la communauté qui remplacent très bien (en fait, c'est vmware qui les a mis à dispo pour modifs)

Explications : https://help.ubuntu.com/community/VMware/Tools
```bash
sudo apt-get install --no-install-recommends open-vm-dkms
sudo apt-get install --no-install-recommends open-vm-tools
```

Mais j'ignore comment utiliser ces outils spéciaux. À suivre...

## Suite

--> suite : [[Activation de l'interface réseau host-only de la machine virtuelle]]

(ou bien retourner à [[Installation d'un serveur unix]])

## Références
http://www.commentcamarche.net/faq/31411-vmware-installer-les-additions-invite-dans-ubuntu