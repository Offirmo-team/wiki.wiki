Une ***gemme*** est un package [[Ruby]].

Voir aussi [[gemset]] et [[rvm]]

## Introduction

Doc :
* http://docs.rubygems.org/read/chapter/20
* ...

Voir aussi :
* http://weblog.rubyonrails.org/2009/9/1/gem-packaging-best-practices
* ...

## Utilisation

## Création d'une gemme
On conseille d'utiliser [[jeweler]]

Liens :
* http://asciicasts.com/episodes/135-making-a-gem
* ...
## Problèmes rencontrés
### Erreur à l'installation d'une gemme
Généralement, l'erreur se produit lors de la compilation d'une gemme native avec [[make]]. Le log est placé dans un fichier *mkmf.log*. Tout le problème est de trouver ce fichier, qui est enfoui au fin-fond d'une arborescence très compliquée : http://forums.pragprog.com/forums/66/topics/500
```bash
find /var/lib/gems/1.8/gems/ -name mkmf.log
```
puis *cat* et c'est bon. Utiliser
```bash
rvm gemdir
```
pour obtenir le chemin où chercher.

### Les gemmes git ne s'affichent pas avec 'gem list'
Apparemment. Cela ne veut pas dire qu'elles n'existent pas.

### Ma gemme est dans le .gemfile mais le require échoue
Un .gemfile n'est pas magique. Pour que les gemmes qui y sont déclarées soient rendues accessibles, il faut un appel correct à bundler :
```bash
require "rubygems"
require "bundler/setup"
```
Dans une application Rails, c'est normalement fait d'office. Mais hors de là, pas obligatoire du tout...

### Désinstaller toutes les gemmes
Si l'on veut repartir au propre. (penser aux [[gemsets|gemset]] aussi)
```bash
gem list | cut -d" " -f1 | xargs gem uninstall -aIx
```
Merci http://blog.zedroot.org/2010/04/ruby-desinstaller-tout-les-gems/

Note : la gemme [[rake]] restera, on ne peut pas enlever cette gemme.