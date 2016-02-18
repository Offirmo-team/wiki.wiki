Voir aussi [[PC]], [[Chrome]], [[Firefox]]...

## Introduction

## Installation
* Déplacer les dossiers utilisateur
* désactiver la défragmentation auto sur les SSD http://www.pcastuces.com/pratique/astuces/3661.htm


## drivers
* [[BÉPO]]


## Apps

### Indispensables
* backup https://technet.microsoft.com/en-us/magazine/2009.04.utilityspotlight.aspx
* [[firefox]], [[chrome]]
* PicPick
  * "save to..." -> Image file
  * "File name" : Screen_%y%m%d-%hh%n_%s%c
  * Enregistrement auto
* Irfan View
  * Extensions -> image only (-pdf)
```cmd
JPG|JPEG|JPE|GIF|BMP|DIB|TIF|TIFF|PNG|PCX|TGA|PCD|SUN|RAS|ICO|AVI|IFF|PPM|PGM|PBM|LBM|WMF|EMF|WAV|PSD|MPG|MPE|MPEG|MID|RMI|MOV|CUR|ANI|DCX|EPS|CLP|CAM|G3|AIF|AU|SND|PSP|PSPIMAGE|ICL|SFW|KDC|RA|MP3|DCM|ACR|FPX|XBM|XPM|DJVU|SWF|FLV|IMG|IW44|WBMP|SGI|RGB|RLE|MED|RLE|SFF|JP2|JPC|J2K|JPF|CRW|B3D|WMA|WMV|TTF|SID|MNG|JNG|RAW|ECW|ASF|TXT|WAD|ICS|IDS|CDR|CMX|NEF|NRW|ERF|ORF|RAF|MRW|DCR|X3F|SRF|ARW|PEF|RW2|RWL|SRW|MOS|3FR|OGG|DWG|DXF|DDS|JPM|PLT|CR2|DNG|PS|AI|CGM|SVG|DCM|HDR|FITS|HDP|WDP|JXR|EXR|WSQ|JLS|WBZ|WBC|MP4|MKV|MTS|M2TS|TS|M2T|M4V|3GP|VOB|MPO|PDN|XCF|WEBP|WEBM|
```
  * Viewing -> show full path
  * Browsing/Editing -> end/begin...
  * File handling -> jump to...
* pdf creator
* VirtuaWin http://virtuawin.sourceforge.net/
  * 4x1
  * raccourcis
* workrave http://portableapps.com/apps/utilities/workrave_portable
* [[webstorm]], [[LogMeTT]]

### à trier
* http://superuser.com/questions/63436/spotlight-equivalent-for-windows-7

### Dev
* TeraTerm Pro avec LogMeTT + collector : http://logmett.com/index.php?/products/teraterm.html

### Image / son / vidéo
Bonne liste http://www.creativebloq.com/productivity/free-alternative-adobes-creative-cloud-21514120

### Jeux
* Dofus
* Steam
* Lego
* AION
* Aura Kingdoms
* WoW
* Guild Wars 2
* ...


## chocolatey !
http://chocolatey.org/

### installation
https://github.com/chocolatey/choco/wiki/Installation

Créer une variable d'environnement globale ?
```cmd
ChocolateyInstall = [custom path]
```
puis dans une ligne de commande normale
```cmd
@powershell -NoProfile -ExecutionPolicy unrestricted -Command "(iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))) >$null 2>&1" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
```

### use
https://chocolatey.org/packages
```cmd
cinst -y keepass
cinst -y picpick.portable  <-- puis aller le chercher dans C:\ProgramData\chocolatey\lib\picpick.portable\Content
cinst -y ~~GoogleChrome Firefox~~ non, trop critique et evergreen de toute façon
cinst -y 7zip notepadplusplus
cinst -y irfanview irfanviewplugins
cinst -y virtuawin
cinst -y kdiff3
cinst -y adobereader pdfcreator
cinst -y dropbox
cinst -y libreoffice
cinst -y ~~steam~~ non, ne marche pas
cinst -y vlc
cinst -y teraterm putty
cinst -y filezilla
cinst -y ~~vagrant virtualbox~~ non, trop critique
cinst -y javaruntime freeplane
cinst -y paint.net
cinst -y itunes picasa
cinst -y f.lux workrave prey
cinst -y gimp audacity
argouml
```

```cmd
choco update all -y
```


## Windows 7

### Sécurité
avira ? Zone alarm ?

### Nettoyage
http://www.howtogeek.com/174705/how-to-reduce-the-size-of-your-winsxs-folder-on-windows-7-or-8/

## Windows 8

### Sécurité
Windows defender

Pb réseau public :
* http://www.online-tech-tips.com/windows-8/change-from-public-to-private-network-in-windows-8/
* http://www.brokenwire.net/bw/Various/120/fix-virtualbox-causes-unidentified-network-on-vista-and-windows-7
* http://superuser.com/questions/395606/how-do-i-set-my-wireless-network-to-be-private-instead-of-public

### config initiale
Barre des tâches
* ne jamais combiner
* + réglages 2è barre
récup place
* http://www.zdnet.com/article/dont-move-your-windows-user-profiles-folder-to-another-drive/
* http://www.zdnet.com/article/windows-7-and-ssds-cutting-your-system-drive-down-to-size/

### apps
* http://www.reviversoft.com/start-menu-reviver/
* http://www.adobe.com/fr/downloads/cs2_downloads/index.html
* http://pcsupport.about.com/od/windows-8/a/open-advanced-startup-options-windows-8.htm

### à trier
* http://www.forum-entraide-informatique.com/t5674-activer-la-confirmation-de-suppression-sous-windows-8
* http://windows.microsoft.com/fr-FR/windows-8/feature-packs
* http://www.itbusiness.ca/it/client/en/slideshow/12-essential-windows-8-apps/
* http://winsupersite.com/windows-8/windows-81-tip-download-windows-81-iso-windows-8-product-key
* http://blogs.technet.com/b/windowsfr/archive/2013/01/03/windows-8-le-d-233-marrage-hybride.aspx

### nettoyage
http://www.howtogeek.com/174705/how-to-reduce-the-size-of-your-winsxs-folder-on-windows-7-or-8/

## Windows 10

### Clé d'install
http://www.microsoft.com/fr-fr/software-download/windows10

### Vie privée
http://www.zdnet.fr/actualites/windows-10-un-os-indiscret-seulement-par-defaut-nos-conseils-39823390.htm

## à trier


### spoon
https://spoon.net/

#### installation
se logger sur le site puis télécharger et installer.

console (admin ?)
```cmd
spoon login
spoon
```

#### utilisation
```cmd
spoon run wordpress/wordpress
```
dans le shell du container, pour quitter, taper
```cmd
exit
```
le conteneur est sauvegardé automatiquement.
```cmd
spoon containers
```
pour voir la liste, puis
```cmd
spoon start <id>
```
pour relancer