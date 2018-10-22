Voir aussi [[gemme]], [[Ruby on Rails]] et [[rvm]]

## Introduction

Tutos :
* +++ https://blog.calendly.com/ruby-gotchas-javascript-developer/
* http://tryruby.org/
* http://www.caliban.org/ruby/rubyguide.shtml
* ...

Références :
* http://www.ruby-doc.org/core/
* ...

Sources :
* http://ruby-doc.org/docs/beginner-fr/xhtml/ch04s02.html
* http://www.rubyist.net/~slagell/ruby/objinitialization.html
* ...

Installation : 

## Sécurité
...

## Installation
http://rubyforge.org/frs/?group_id=167

Utiliser rvm:

### rvm
https://rvm.io/
```bash
brew update
brew doctor
brew install gnupg openssl
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable
rvm autolibs read-only    # cf http://stackoverflow.com/a/19696719/587407
rvm install ruby-2.4 --with-openssl-dir=`brew --prefix openssl`
which ruby
which gem
gem install bundle
```


## Utilisation

Très utile : *irb* = interactive ruby console

Ruby est souvent utilisé pour faire des DSL : http://jroller.com/rolsen/entry/building_a_dsl_in_ruby

## Développement
### Exceptions
#### Gérer les exceptions
http://stackoverflow.com/questions/3694153/catch-all-exceptions-in-a-rails-controller
```ruby
begin
  # do something dodgy
rescue ActiveRecord::RecordNotFound
  # handle not found error
rescue ActiveRecord::ActiveRecordError
  # handle other ActiveRecord errors
rescue # StandardError
  # handle most other errors
rescue Exception => e # here we grab the exception
  # handle everything else
  puts e.message
  puts e.backtrace.inspect
end
```

#### Arborescence des exceptions
Voir la table http://rubylearning.com/satishtalim/ruby_exceptions.html, avec notamment :
* NotImplementedError
* ArgumentError
* RuntimeError

### Divers
* http://eli.thegreenplace.net/2006/04/18/understanding-ruby-blocks-procs-and-methods/

#### Vérifier les paramètres
On peut lancer une exception sur mauvais paramètres de la manière suivante :
```ruby
raise ArgumentError, "Name too big"
```
on peut faire des choses plus puissantes comme retirer nos méthodes internes de la stack trace affichée : http://phrogz.net/programmingruby/tut_exceptions.html

Ne pas hésiter à utiliser TypeError également, cf. http://redmine.ruby-lang.org/issues/show/2830
#### Tableaux
Action sur tous les éléments d'un tableau : http://www.benjaminbooth.com/tableorbooth/2006/12/ruby_arrays_sel.html

```ruby
.map/.select, .collect
```
assignation massive : http://nathanhoad.net/ruby-multiple-assignment
```ruby
a, b, c, d = [1, 2, 3, 4]
```
et aussi
```ruby
return a, b, c, d (équivalent à retourner un tableau)
```

### Objet
Docs :
* http://www.techotopia.com/index.php/Ruby_Object_Oriented_Programming
* http://strugglingwithruby.blogspot.com/2009/03/accessors.html
* ...

#### Variables et méthodes de classe
J'ai toujours des problèmes avec ça.
```ruby
class Foo
   CONSTANTE = 12
   @@variable_de_classe = 33

   def self.methode_de_classe
      ...
   end
end
```
Mais comment y accède-t-on ?
* depuis l'extérieur :
```ruby
Foo::@@variable_de_class non ! ne fonctionne pas !
Foo::methode_de_class
```
* depuis l'intérieur
```ruby
CONSTANTE
@@variable_de_class
self.class.methode_de_class
```

#### Métaprogrammation
.camelize, .pluralize, .singularize, .descendants...

```ruby
define_method(zzz) do
  ...
end
```

* Rélectivité : http://www.ruby-forum.com/topic/142523
```ruby
Fixnum.instance_methods
String.method_defined?(:length)
```

## Débogage
### Débogage aux traces
```ruby
fail "message"
warn "message"
```

Surveiller une exception :
```ruby
begin
...
rescue
  debugger
end
```

### Encodage des fichiers
http://blog.grayproductions.net/articles/ruby_19s_three_default_encodings

## Avancé
* https://speakerdeck.com/jeg2/10-things-you-didnt-know-ruby-could-do

### Interface avec d'autres langages
Voir [[FFI]] et [[SWIG]].

### Threads & co.
* http://www.ruby-doc.org/docs/ProgrammingRuby/html/tut_threads.html
* http://pragdave.blogs.pragprog.com/pragdave/2007/12/pipelines-using.html

### D'internet
* http://stackoverflow.com/questions/839997/better-way-to-fill-a-ruby-hash
* http://www.skorks.com/2009/09/using-ruby-blocks-and-rolling-your-own-iterators/
* http://www.skorks.com/2009/08/how-a-ruby-case-statement-works-and-what-you-can-do-with-it/

### method missing
* http://www.thirdbit.net/articles/2007/08/01/10-things-you-should-know-about-method_missing/
* http://railstips.org/blog/archives/2009/08/07/patterns-are-not-scary-method-missing-proxy/
* http://blog.hasmanythrough.com/2006/8/13/how-dynamic-finders-work

## Problèmes rencontrés
### ERROR: Failed to build gem native extension.
### Class constants
Hard to use.


## Divers
Gem : gem est inclus dans les dernières versions de Ruby.


Libs utiles :

```bash
gem install rails
gem install hpricot
gem install Mechanize
```


http://rubyforge.org/projects/mechanize/

http://rubygems.org/gems/hpricot

http://nokogiri.org/

http://stackoverflow.com/questions/839997/better-way-to-fill-a-ruby-hash