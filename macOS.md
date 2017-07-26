Voir aussi [[iDevice]], [[Windows]], [[Linux]], [[BÉPO]], [[dev env]]...


## Sécurité
https://github.com/drduh/macOS-Security-and-Privacy-Guide (couvre aussi l'installation)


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
  * Dashlane
  * Slack
  * https://itunes.apple.com/fr/app/the-unarchiver/id425424353?mt=12

## Réglages
* Désactiver Boot Chime http://osxdaily.com/2012/11/04/disable-mac-boot-chime/
* Désactiver l'indexation de zones lourdes / lentes (git, disques usb)
* trackpad:
  * right click
* clavier
  * Raccourcis
    * Mission control
      * libérer F11 et F12
    * Spotlight
      * libérer pomme espace

## Outils

Manuels
* [[Chrome]]
* [[Firefox]]
* Interface
  * ++ http://www.irradiatedsoftware.com/sizeup/
  * ++ Beta https://bahoom.com/hyperswitch
  * XXX demo https://bahoom.com/hyperdock
  * http://www.irradiatedsoftware.com/cinch/
  * https://brawersoftware.com/products/ubar
* screensave http://padbury.me/clock/
* stretchly https://github.com/hovancik/stretchly/releases
* https://freemacsoft.net/appcleaner/
* https://www.virtualbox.org/wiki/Downloads
* https://www.macbartender.com/
* https://bjango.com/mac/istatmenus/
* https://www.alfredapp.com/
* https://justgetflux.com/
* http://www.coconut-flavour.com/coconutbattery/
* http://www.xnview.com/en/xnviewmp/#downloads
* http://store.steampowered.com/about/
* https://www.playonmac.com/fr
* https://www.keepassx.org/downloads or https://keepassxreboot.github.io/download#mac
* https://www.jitouch.com/
* https://bjango.com/mac/istatmenus/
* https://github.com/fikovnik/ShiftIt

## dev env
https://github.com/Offirmo/open-source-dev-env

* [[webstorm]]
* http://brew.sh/
* https://www.iterm2.com/
* http://kdiff3.sourceforge.net/
* git-cola (voir mon build)
* http://blog.fosketts.net/2015/10/06/the-best-mac-os-x-terminal-font-glass-tty-vt220/
* https://hyper.is/
* see also https://dev.to/mrkaran/my-development-setup-on-a-macbook
* http://origami.design/
* https://github.com/almonk/shrink2

brew :-(
```bash
su - admin
brew install yarn gnupg
```

Ruby (need brew gnupg)
* L'installer en admind'abord pour être sûr d'avoir toutes les deps ?
```bash
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable
(reload terminal)
rvm autolibs read-only    # cf http://stackoverflow.com/a/19696719/587407
rvm install ruby-2.4
which ruby
which gem
gem install bundle
```

```



## Utilisation
```sh
su - admin
sudo vim /private/etc/hosts
```


## Problèmes rencontrés

### inbootable: single user mode
https://support.apple.com/en-us/HT201573

...