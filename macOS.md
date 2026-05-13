Voir aussi [[iDevice]], [[Windows]], [[Linux]], [[BÉPO]], [[dev env]]...

https://github.com/Offirmo/open-source-dev-env

online emulation
* https://system7.app/
* https://macos8.app/
* https://blog.persistent.info/2022/03/blog-post.html
* https://linearmouse.app/


## Sécurité
https://github.com/drduh/macOS-Security-and-Privacy-Guide (couvre aussi l'installation)


## Réglages

### Système
Last: Tahoe 26.4

Général
* software updates
* Date & Time
  * 24h
* Language & Region
  * Preferred languages: add french
  * USA (most vanilla/compatible possible)
  * measurement system: metric
  * First day of the week: Monday
  * Date format YYYY-MM-DD

Appearance
* sidebar icon size: small
* (remove fancy things to save power)
* show scrollbars: always

Desktop & Dock
* Dock
  * size: Large
  * position: Left
  * [x] auto hide dock
* Menu bar
  * [x] auto hide menu bar
  * 50 recent items
* Windows & Apps
  * [x] Ask to keep changes when closing documents
  * [ ] **important** Close windows when quittinq an app
* Mission control
  * [ ] automatically rearrange spaces
  * [ ] displays have separate spaces
  * dashboard: Off (saves GPU)
  * shortcuts: remove them all
* Wallpaper
  * simple color #593C46

* Users & Groups
  * create a dedicated user "brew" (admin)

Keyboard
* Raccourcis
  * tout enlever!!!
* Input sources
  * add Bépo (French 1+ or Other 0+)
  * ATTENTION ajouter un nouveau clavier ACTIVE DES RACCOURCIS POUR CHANGER, les enlever!
  * "All input sources"
    * [x] show input menu in menu bar
    * [ ] Add period with double space https://www.reddit.com/r/MacOS/comments/1519uwt/how_do_i_turn_off_period_after_double_space/


Trackpad
* Point & click
  * [ ] Look up & data
  * [x] secondary click -> right corner
  * [x] tap to click
* Scroll & zoom
  * natural
* More gestures
 * ...

---



Desktop and Screen saver
* starts after 5 mins

Spotlight
* Privacy
  * Désactiver l'indexation de zones lourdes / privée (git, disques usb): `.cache` `.npm` `.nvm` `.ssh` 



Security & Privacy
* require password immediately
* analytics: off
* advertising

----

Bluetooth
* show in menu bar

Energy saver
* Turn display off...



----

iCloud
* ...

---

Users and groups
* remove some startup apps

Time Machine
* exclude: ![screen shot 2018-12-17 at 17 35 59](https://user-images.githubusercontent.com/603503/50070496-53d32180-0222-11e9-8dee-ef164601b003.png)

***

* augmenter limite de fichiers https://gist.github.com/abernix/a7619b07b687bb97ab573b0dc30928a0
* Désactiver Boot Chime http://osxdaily.com/2012/11/04/disable-mac-boot-chime/


### finder
right-click -> show view options

### Music
- desactivate "copy files in library"


## Outils
* https://brew.sh/ à installer en tant qu'utilisateur sudoer (voir ODE)
* https://getkap.co/ An open-source screen recorder built with web technology

Manuels
* https://bit.ly/offirmo--bootstrap
* (NO brew) https://www.virtualbox.org/wiki/Downloads
* [[jeux vidéos]]

Tosort
  * http://www.irradiatedsoftware.com/cinch/
  * https://brawersoftware.com/products/ubar
* stretchly = periodic breaks https://github.com/hovancik/stretchly/releases
* https://freemacsoft.net/appcleaner/
* http://www.coconut-flavour.com/coconutbattery/
* https://www.jitouch.com/
* https://github.com/fikovnik/ShiftIt

### SizeUp
![Screen Shot 2023-01-08 at 14 48 13](https://user-images.githubusercontent.com/603503/211234053-4a566ff1-4e9a-4215-bbb2-12434b4639a2.png)


## dev env
https://github.com/Offirmo/open-source-dev-env

### [[webstorm]]


### iTerm2
* https://www.iterm2.com/

Settings -> General -> preferences
1. [x] load prefs from `/Users/XXX/work/src/off/open-source-dev-env/misc/iterm2/prefs`
1. save changes when quitting
1. DO NOT copy when prompted
1. relaunch iTerm 

General
* Closing
  * [ ] "confirm.." x2
* Window
  * [x] Smart window placement

Appearance
* ...

Profiles
* colors
  * load from `opensource-dev-env/misc solarized`
* text
  * Fira Code retina 13pt
* Terminal
  * unlimited scrollback
  * terminal may report window title

Keys
* ...

### misc
* (brew) http://kdiff3.sourceforge.net/
* (brew) git-cola
* https://hyper.is/
* see also https://dev.to/mrkaran/my-development-setup-on-a-macbook

Ruby: voir [[Ruby#installation]]


## Utilisation
```sh
su - admin
sudo vim /private/etc/hosts
```


## Installation
* démarrer avec pomme-R
* install normale, journalisé sensible à la casse (filevault plus tard)
* bootcamp
  * besoin d'un ISO windows https://www.microsoft.com/fr-fr/software-download/windows10ISO
  * puis install standard https://github.com/Offirmo-team/wiki/wiki/Windows
  * instructions https://support.apple.com/fr-fr/HT201468
* activer filevault, pour tous les utilisateurs devant pouvoir se logguer (pas forcément pour admin ?)
* Bépo http://bepo.fr/wiki/Installation
* App store:
  * xcode !!!
  * Dashlane (ou pas? tel direct si possible)
  * Slack (ou pas, via station)
  * aller dans le store et réinstaller
* dropbox https://www.dropbox.com/install


## misc

### gaming
https://github.com/iVoider/PlayCover

### i devices
https://imazing.com/


## Problèmes rencontrés

### inbootable: single user mode
https://support.apple.com/en-us/HT201573

...