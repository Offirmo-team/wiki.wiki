Voir aussi [[iDevice]], [[Windows]], [[Linux]], [[BÉPO]], [[dev env]]...

https://github.com/Offirmo/open-source-dev-env

## Sécurité
https://github.com/drduh/macOS-Security-and-Privacy-Guide (couvre aussi l'installation)


## Réglages

### Système
Last: 10.15 Mojave

---
Général
* small
* [x] auto hide menu bar
* show scrollbars: always

Desktop and Screen saver
* starts after 5 mins

Dock
* Large
* Left
* [ ] Show recent in Dock

Mission control
* [ ] automatically rearrange spaces
* [ ] displays have separate spaces
* dashboard: Off (saves GPU)
* shortcuts: remove them all

Languages & Region
* Australia
* Preferred languages: add french

Security & Privacy
* require password immediately
* analytics: off
* advertising

Spotlight
* Privacy
  * Désactiver l'indexation de zones lourdes / privée (git, disques usb): `.cache` `.npm` `.nvm` `.ssh` 

----

Energy saver
* Turn display off...

Keyboard
* Raccourcis
    * Mission control
      * libérer F11 et F12
* Input sources
  * add Bépo


Trackpad
* Point & click
  * right click
* Scroll
  * natural

----

iCloud
* ...

***

Users and groups
* remove some startup apps

Time Machine
* exclude: ![screen shot 2018-12-17 at 17 35 59](https://user-images.githubusercontent.com/603503/50070496-53d32180-0222-11e9-8dee-ef164601b003.png)

***

* augmenter limite de fichiers https://gist.github.com/abernix/a7619b07b687bb97ab573b0dc30928a0
* Désactiver Boot Chime http://osxdaily.com/2012/11/04/disable-mac-boot-chime/

### finder
right-click -> show view options


## Outils
* http://brew.sh/ à installer en tant qu'utilisateur: 
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew cask install iterm2 keepassx station dropbox adobe-acrobat-reader virtualbox steam
```

Manuels
* [[Chrome]]
* [[Firefox]]
* station via brew (ou getstation.com)
* Interface
  * ++ http://www.irradiatedsoftware.com/sizeup/
  * ++ Beta https://bahoom.com/hyperswitch
  * XXX demo https://bahoom.com/hyperdock
  * http://www.irradiatedsoftware.com/cinch/
  * https://brawersoftware.com/products/ubar
* screensave http://padbury.me/clock/
* stretchly https://github.com/hovancik/stretchly/releases
* https://freemacsoft.net/appcleaner/
* (or brew) https://www.virtualbox.org/wiki/Downloads
* https://www.macbartender.com/
* https://bjango.com/mac/istatmenus/
* https://www.alfredapp.com/
* (no longer needed) https://justgetflux.com/
* http://www.coconut-flavour.com/coconutbattery/
* http://www.xnview.com/en/xnviewmp/#downloads
* (or brew) http://store.steampowered.com/about/
* https://www.playonmac.com/fr
* (or brew) https://www.keepassx.org/downloads or https://keepassxreboot.github.io/download#mac
* https://www.jitouch.com/
* https://bjango.com/mac/istatmenus/
* https://github.com/fikovnik/ShiftIt

## dev env
https://github.com/Offirmo/open-source-dev-env

### [[webstorm]]

### iTerm2
* https://www.iterm2.com/

General
* [ ] Closing: untick "confirm.." x2
* [x] load preferences from `/Users/xxxx/work/src/off/open-source-dev-env/misc/iterm2/prefs`
* [x] save changes when quit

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
* http://kdiff3.sourceforge.net/
* git-cola (voir mon build)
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


## Problèmes rencontrés

### inbootable: single user mode
https://support.apple.com/en-us/HT201573

...