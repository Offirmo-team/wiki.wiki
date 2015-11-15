Voir aussi [[Java]]

## Introduction

## Installation
```bash
sudo apt-get install openjdk-7-jre
sudo apt-get install xorg
```

http://blog.miguelfc.com/2007/07/change-keyboard-layout-in-xming_19.html

télécharger et décompresser eclipse CDT (attention 32/64 bits)

```bash
bépo
telech (attention 64 bits)
```

## Initialisation
* Général
  * Appearance
    * Colors and fonts -> taille 12
  * Editors
    * size of recently opened
    * Text editors : tab width, show line num, show whitespaces
      * whitespace : disable "line feed"
* C/C++
  * Editor
    * Folding
      * initially fold...

## Avancé

### remote debugging

## Problèmes rencontrés

### Lancement sous [[Windows]]
Il faut indiquer manuellement à eclipse le chemin de la JVM. De plus, si on utilise eclipse 64 bits, il faut une JVM 64 bits (pas installée par défaut par openoffice notamment)
* installer une JVM 64 bits
* noter son emplacement sur le disque, exemple :
```bash
C:\Program Files\Java\jdk1.6.0_25\bin\javaw.exe
```
* l'indiquer dans le fichier *eclipse.ini* à la racine d'eclipse :
```bash
-vm
C:\Program Files\Java\jdk1.6.0_25\bin\javaw.exe
```
* cf. http://wiki.eclipse.org/FAQ_How_do_I_run_Eclipse%3F et http://www.eclipse.org/forums/index.php/m/722134/