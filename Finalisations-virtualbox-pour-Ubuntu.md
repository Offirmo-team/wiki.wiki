(arrivée sur cette page depuis [[Installation d'un serveur unix]])

Voir aussi [[VirtualBox]]

Références :
* https://www.virtualbox.org/manual/ch04.html#idp11577648

## additions

### Prérequis
Conformément à la documentation, on installe quelques paquets pré-requis :
```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install dkms
```

On installe ensuite d'autres paquets requis (non documentés) :
```bash
sudo apt-get install build-essential
sudo apt-get install linux-headers-`uname -r`   <-- rien ne fonctionne hors de ce niveau de précision
sudo apt-get install xorg
```

### Installation
```bash
sudo mount /dev/cdrom /media/cdrom
cd /media/cdrom
sudo sh ./VBoxLinuxAdditions.run
```
et si tout va bien
```bash
sudo reboot
```

### Mise à jour (à postériori)
Vu ce qu'on a installé plus haut, il faut en théorie réinstaller les additions :
* à chaque mise à jour du noyau
* à chaque mise à jour de VirtualBox

L'exécution du script d'install nettoie l'install précédente, donc il suffit de le relancer.

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install linux-headers-`uname -r`   <-- au cas où la version aurait changé

sudo mount /dev/cdrom /media/cdrom
cd /media/cdrom
sudo sh ./VBoxLinuxAdditions.run
```


## Suite
--> [[Activation de l'interface réseau host-only de la machine virtuelle]]

(ou bien retourner à [[Installation d'un serveur unix]])