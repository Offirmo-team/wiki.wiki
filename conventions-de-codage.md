À appliquer avec intelligence, évidemment.

Voir aussi :
* http://code.google.com/p/google-styleguide/
* http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml
* mode psychologie inversée ;-) https://github.com/Droogans/unmaintainable-code#how-to-write-unmaintainable-code

## Conventions générales

### Indentation
Tabs intelligents

***ATTENTION*** certains éditeurs uniformisent automatiquement les tabulations/fins de ligne ou autre. Cela induit des problèmes de merge très important. L'usage de ces fonctions est donc à proscrire.

Il est permis de faire des modifications de masse sous certaines conditions :
* la modification doit faire que le fichier se rapproche des conventions de codage
* Le fichier doit être comité avant et après, de façon à ce que...

### Caractéristiques des fichiers
* UNIX
* un EOL en fin de fichier
* ANSI ou UTF-8 sinon, sans BOM si possible

### Structures de contrôle

### Conventions de nommage
* Symboles en anglais (correct !)
* Commentaires en anglais (de préférence)

create / destroy
* new / delete
* create / destroy
* terminate ? disable ?
* ...

start / stop
* start / stop / is_started
  * feel like stop/start is like pause / unpause
* startup / shutdown / is_started
  * correctly convey the feeling that a lot is done in both methods
* ...



## Conventions particulières Ruby
* utiliser do...end de préférence à {}
* utiliser then même si pas obligatoire

## Conventions particulières JavaScript

## Conventions particulières XML
## Conventions particulières web
* http://isobar-idev.github.io/code-standards/

## Conventions particulières C