Voir aussi [[Windows]], [[macOs]]

## Introduction

## Personalisation

### Réglages de base
* clic-droit > désactiver barre d'outil des modules
* corriger le niveau de zoom : https://support.mozilla.org/fr/questions/963759
* Personnaliser la barre d'outils :
  * petites icônes
* empêcher le blocage du copier-coller about:config dom.event.clipboardevents.enabled false http://digiwonk.wonderhowto.com/how-to/re-enable-copy-paste-annoying-sites-block-0155910/
* `about:config`
  * `browser.newtab.url` --> `about:superstart`
  * `browser.newtabpage.enabled` --> false
  * `browser.newtab.url` --> `about:superstart` (grrrr !)
  * `dom.event.clipboardevents.enabled` --> `false` http://digiwonk.wonderhowto.com/how-to/re-enable-copy-paste-annoying-sites-block-0155910/
* Home page `about:superstart`

### Extensions

#### Indispensables
* [uMatrix](https://addons.mozilla.org/en-US/firefox/addon/umatrix/) (or [uBlock](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/))
* Dashlane / LastPass
* [download manager tweak](https://addons.mozilla.org/en-US/firefox/addon/download-manager-tweak/)
  * "Télécharger les fichiers vers..." -> "toujours demander"
  * "gestionnaire de téléchargements" -> "Ouvrir dans un onglet"
* [Hide Caption Titlebar Plus](https://addons.mozilla.org/en-US/firefox/addon/hide-caption-titlebar-plus-sma/)
  * system titlebar -> ... always hidden
* et thème "faible taille" qui va avec https://addons.mozilla.org/fr/firefox/addon/fxopera/
* Lazarus
* pushbullet
* [remove cookies for site](https://addons.mozilla.org/fr/firefox/addon/remove-cookies-for-site/)
* StartupMaster
* [Super Start](https://addons.mozilla.org/en-US/firefox/addon/super-start/)
  * en page de démarrage
  * mode compact
  * + mettre le mdp global
* [Tab Mix Plus](https://addons.mozilla.org/en-US/firefox/addon/tab-mix-plus/)
  * Actions > Ouverture des onglets » Ouvrir des onglets depuis… (tout)
  * Actions > Fonctionnalités des onglets » ctrl-tab
  * Apparence > Onglet » Surligner… onglet courant
  * Menu > Menu contextuel des onglets » (en enlever)
* Text Link
* [Tree Style Tab](https://addons.mozilla.org/en-US/firefox/addon/tree-style-tab/)
  * Position du panneau des onglets : à gauche
  * Menu : en enlever
  * Arborescence > -> Décocher "Lorsqu'une nouvelle arborescence apparaît..." et "Lorsqu'un onglet devient actif..."
* RightToClick https://addons.mozilla.org/fr/firefox/addon/righttoclick/


#### Seulement sur PC perso

#### à trier
* …

plugins utiles :
* Tab Counter : https://addons.mozilla.org/fr/firefox/addon/tab-counter/?src=api
* UnloadTab : https://addons.mozilla.org/fr/firefox/addon/unloadtab/?src=api

## Problèmes rencontrés
* https://support.mozilla.org/en-US/kb/firefox-hangs-or-not-responding

* désactiver l'accélération matérielle si intel :
  * soit case à cocher
  * soit rechercher *gfx.direct2d.disabled* et le passer à *true* (cf. http://kb.mozillazine.org/Thunderbird_5.0_-_New_Features_and_Changes#Font_rendering_and_performance_issues)
