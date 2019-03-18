http://www.raspberrypi.org/ voir aussi [[WRT1900AC]], [[vagrant]], [[linux]], [[administration unix]]

## Introduction
Mini PC arm pour éducation et bidouille.

Histoire intéressante : http://www.raspberrypi.org/about/

Resources
* forum français http://www.raspberrypi.org/forums/viewforum.php?f=65
* site français http://www.framboise314.fr/
* conseils en tout genre http://www.tropfacile.net/doku.php

Prez en français http://www.techartgeek.com/tech/mini-dossier-raspberry-pi/


## Achat / équipement
http://blog.broadcom.com/raspberry-pi/want-wi-fi-for-your-raspberry-pi-broadcom-adapter-brings-connectivity-with-less-power/

## Installation

* Forum pour débutants http://www.raspberrypi.org/forums/viewforum.php?f=91
* 2019 instructions https://dev.to/teamxenox/make-a-linux-dev-server-for-less-than-50life--3gc7

### NOOBS
Trivial. Mais prend de la place sur la carte...

### Général
* ++ config http://elinux.org/RPi_config.txt
* http://www.raspberrypi.org/documentation/configuration/config-txt.md

#### Un script pour envoyer son IP par mail : TODO http://www.raspberrypi.org/fresh-coffee-at-mailchimp/

### [[Raspbian]]
* http://www.raspbian.org/
* http://www.raspbian.org/RaspbianDocumentation

#### utilitaire raspi-config

Commencer immédiatement par : advanced -> mettre à jour, puis
Base
* locale
 * en gb UTF-8 <-- ne pas se fatiguer avec autre chose
* timzeone
 * Paris
* keyboard
 * typematric ezreach 2030
 * fr -> bépo EU normal

boot to desktop

advanced
* hostname
* ssh on
* update this tool to the latest version

La config peut être relancée après coup avec
```bash
sudo raspi-config
```

#### [[VNC]] server avec autostart
page officielle http://www.raspberrypi.org/documentation/remote-access/vnc/

Marche pas, tout pourri, ne fait même pas ce qu'on veut : utiliser la technique "x11vnc + remote display" ci-dessous

#### x11vnc + remote display
* La bible (général) : https://help.ubuntu.com/community/VNC#Accessing_your_PC_over_the_Internet
* http://www.straightrunning.com/XmingNotes/pixming.php
* http://codechief.wordpress.com/2013/07/17/setting-up-raspberry-pi-for-headless-mode-with-x11vnc/

retirer "no listen" http://linux.developpez.com/formation_debian/export-display.html

```bash
sudo apt-get install x11vnc
sudo apt-get install x11-xserver-utils x11-apps  xdm (?)
```

Puis
* windows putty avec 5900 bindés
```bash
x11vnc -safer -localhost -nopw -once -display :0
```
* unix
```bash
ssh -C -f -L 5900:localhost:5900 pi@172.30.1.215 x11vnc -safer -localhost -nopw -once -display :0
```

Puis vnc client (à installer !) sur localhost:5900

* http://xmodulo.com/2013/07/how-to-speed-up-x11-forwarding-in-ssh.html
* http://unix.stackexchange.com/questions/26936/how-to-speed-up-x-over-fast-connection-especially-over-ssh
* http://zweije.home.xs4all.nl/xauth.html

```bash
sudo apt-get install xtightvncviewer
```

#### VLC

Galère.

Essayer de le récupérer précompilé :
* http://intensecode.blogspot.fr/2013/10/download-compiled-vlc-with-hardware.html

Sinon essayer de le recompiler soi-même :
* http://intensecode.blogspot.fr/2013/10/tutorial-vlc-with-hardware-acceleration.html
* Install VLC w/hardware acceleration http://www.raspberrypi.org/forums/viewtopic.php?f=63&t=83406

#### monitoring
http://www.tropfacile.net/doku.php/raspberry-pi/comment-monitorer-son-raspberry-rpi-monitor


### XBMC / OpenElec
* http://www.raspberrypi.org/tag/xbmc/

* http://wiki.xbmc.org/?title=Raspberry_Pi
* http://www.lesnumeriques.com/disque-dur-multimedia/pas-a-pas-installer-xbmc-sur-raspberry-pi-a1683.html

## Utilisations

### Streaming distant
Très dur -> évaluer chromecast... https://www.google.fr/intl/fr/chrome/devices/chromecast/

Raspbian + vlc / omxplayer semble non fiable. Essayer xbmc / openelec ?
* XBMC pour xbox http://dandar3.blogspot.co.uk/2010/12/vlc-streaming-transcoding-to-xbmc-for.html

"streaming desktop to raspberry"
* indique très dur, pas fiable http://the.taoofmac.com/space/hw/RaspberryPi/Streaming#
* http://raspberrypi.stackexchange.com/questions/8607/stream-pc-screen-to-raspberry-pi
* Low Latency Desktop Stream to Raspberry Pi using Hardware Decoding (ne marche pas) https://coderwall.com/p/xll1aa
* http://www.geekzone.co.nz/forums.asp?forumid=84&topicid=144128


## maintenance
```bash
sudo apt-get update
sudo apt-get upgrade
```

### faire de la place
Utile si petite carte (4Go) et notamment pour installer VLC précompilé
* What to remove to minimize Raspbian http://www.raspberrypi.org/forums/viewtopic.php?f=66&t=57001