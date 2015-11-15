Les *gemset* sont une fonctionnalité très intéressante de [[gemmes]] [[Ruby|RVM]] pour gérer les [[gemme]].

Page officielle : http://rvm.beginrescueend.com/gemsets/

Voir aussi : http://railstutorial.org/ruby-on-rails-tutorial-book#sec:install_ruby et http://rvm.beginrescueend.com/gemsets/

## Introduction

## Utilisation

### Créer un gemset
#### Entièrement nouveau
```bash
rvm gemset create 1.8.7-p174@rails2tutorial
rvm gemset create 1.9.2-p0@rails3tutorial
rvm gemset create TM20110105
```

#### À partir d'un gemset existant
http://rvm.beginrescueend.com/gemsets/copying/
```bash
rvm gemset copy 1.9.2-p0 @test20110105c
```

### Utiliser un gemset
#### Manuellement
```bash
rvm gemset use test20110105
```
ou
```bash
rvm gemset use test20110105 --default
```

Rappel : on peut vérifier les [[gemmes|gemme]] installées en faisant
```bash
gem list --local
```

#### Automatiquement
http://everydayrails.com/2010/09/13/rvm-project-gemsets.html
a l'air compliqué...

### Vérifier le gemset
rvm gemset name

### Lister les gemset
```bash
rvm gemset list_all
```

### Supprimer un gemset
```bash
rvm gemset delete albinochipmunk