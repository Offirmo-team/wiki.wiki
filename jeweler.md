**jeweler** est un outil pour créer facilement des [[gemmes|gemme]] [[ruby]]

## Introduction

Documentation :
* https://github.com/technicalpickles/jeweler
* http://technicalpickles.com/posts/craft-the-perfect-gem-with-jeweler/
* http://asciicasts.com/episodes/183-gemcutter-jeweler

Autre outils similaires :
* http://newgem.rubyforge.org/

## Utilisation
Création de la gemme :
```bash
jeweler the-perfect-gem --rspec --create-repo
rake version:write MAJOR=0 MINOR=1 PATCH=0
```
Ensuite on code et on teste
```bash
rspec spec
```
Puis, quand tout va bien, on tente l'install locale
```bash
rake install
```
Puis on push
```bash
rake release
```

Suite du développement :
```bash
rspec spec
rake version:bump:patch # 1.5.1 -> 1.5.2
rake version:bump:minor # 1.5.1 -> 1.6.0
rake version:bump:major # 1.5.1 -> 2.0.0
rake release
```

## Avancé
* http://stackoverflow.com/questions/8487218/how-to-add-more-owners-to-a-gem-in-rubygem

## Problèmes rencontrés