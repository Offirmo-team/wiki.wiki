Voir aussi [[Installation de Ruby on Rails]] et [[Création d'une nouvelle application RoR]].

Voir aussi [[Ruby]], [[rvm]], [[gemme]], [[rspec]], [[rdoc]], [[Active scaffold]], [[git]], [[braid]]...


## Introduction

Ce qu'il faut comprendre :
* les migrations
* [[ActiveRecord]], et notamment :
  * importe automatiquement les infos de la base de donnée
  * notamment les attributs

Sources :
* http://guides.rubyonrails.org/index.html
* ...

Références :
* http://api.rubyonrails.org/
* ...

Tutoriels :
* http://railsforzombies.org
* http://railstutorial.org/ruby-on-rails-tutorial-book
* ...

Autres :
* http://wiki.rubyonrails.org/start
* exemple d'appli RoR avec de bons plugins : http://www.locomotivecms.com/features
* veille techno ! http://railsrumble.com/

## Sécurité
http://peepcode.com/products/rails-security-audit-pdf

### Fuites dans les logs
http://railstutorial.org/chapters/sign-up#code:password_filtering

### Mass assignment
http://railspikes.com/2008/9/22/is-your-rails-application-safe-from-mass-assignment
https://github.com/mhartl/find_mass_assignment#readme

## Modèle

### ActiveRecord
Les classes du modèle qui devront être stockées en base de donnée dériverons d'[[ActiveRecord]]. Attention, on ne peut pas faire n'importe quoi avec de telles classes ! (et c'est normal) Certains noms de colonne sont réservés.

Liens intéressants :
* http://ar.rubyonrails.org/
* http://en.wikibooks.org/wiki/Ruby_on_Rails/ActiveRecord/Naming
* http://api.rubyonrails.org/classes/ActiveRecord/Base.html

#### Validation
* http://edgeguides.rubyonrails.org/active_record_validations_callbacks.html
Nouveau format de validation : http://lindsaar.net/2010/1/31/validates_rails_3_awesome_is_true
```ruby
validates :contact_email,
   :acceptance => Boolean
   :confirmation => Boolean
   :exclusion => { :in => Ennumerable }
   :inclusion => { :in => Ennumerable }
   :format => { :with => Regexp }
   :length => { :minimum => Fixnum, maximum => Fixnum, }
   :numericality => Boolean
   :presence => Boolean
   :uniqueness => Boolean
```

#### Filtrage
Tous les détails ici : http://edgeguides.rubyonrails.org/active_record_querying.html
```ruby
The methods are:
   * where
   * select
   * group
   * order
   * limit
   * offset
   * joins
   * includes
   * lock
   * readonly
   * from
   * having
```

#### Observers
```ruby
rails generate observer audit
```
* http://jamesgolick.com/2009/8/5/observational-better-observers-for-activerecord.html
* http://api.rubyonrails.org/classes/ActiveRecord/Observer.html
* http://snippets.dzone.com/posts/show/4789


#### Héritage d'ActiveRecords
L'héritage dans le cas d'objets mappés en base de donnée se fait par une méthode appelée STI. On peut faire de la STI avec ActiveRecord, il faut créer une colonne "type" et laisser rails gérer.
Changer la colonne :
```ruby
set_inheritance_column :ruby_type
```

#### Classe abstraite
On peut simuler une classe abstraite avec *self.abstract_class = true* http://www.harukizaemon.com/2006/10/abstract-activerecord-classes-by.html mais cela ne marche plus avec la STI http://railsforum.com/viewtopic.php?id=32788
* Dans la classe mère :
```ruby
# This is a trick to make this class kind of "abstract"
# when we are unable to use abstract_class due to STI
validates_presence_of :type, :message => "This class is abstract, you cannot instantiate it."
```
* Dans une sous-classe :
```ruby
# This is a trick to make this class kind of "abstract"
# when we are unable to use abstract_class due to STI
validates_exclusion_of :type, :in => %w(NaturalPerson), :message => "This class is abstract, you cannot instantiate it."
```

#### Autres
callbacks, locking (+n° de version), etc.
* http://api.rubyonrails.org/classes/ActiveRecord/Callbacks.html
* http://ar.rubyonrails.org/classes/ActiveRecord/Locking/Optimistic.html

### generate
La commande *rails generate* permet beaucoup de choses, mais principalement de créer des modèles et des contrôleurs. Doc intéressante : http://www.viget.com/extend/rails-3-generators-the-old-faithful/

Pour les modèles, on peut donner les types : (http://en.wikibooks.org/wiki/Ruby_on_Rails/ActiveRecord/Migrations)
You can choose from a variety of datatypes that go with ActiveRecord. The most common types are:
* string
* text
* integer
* decimal
* timestamp
* references
* boolean


## Persistence
Très bonne doc ici : http://en.wikibooks.org/wiki/Ruby_on_Rails/ActiveRecord/Migrations
et ici http://edgeguides.rubyonrails.org/migrations.html

http://www.dizzy.co.uk/ruby_on_rails/cheatsheets/rails-migrations

### Commande db:
Commandes utiles :
* *rake db:seed* -> exécute le fichier *db/seed.rb* supposé contenir du code pour remplir la base avec des valeurs de démarrage indispensables
* *rails generate migration AddPartNumberToProducts* -> Créer sa propre migration. Le contenu de la migration peut être déduit du nom fourni sur Rails parvient à reconnaître une structure. Voir ci-après.
* *rake db:rollback* -> inverse la dernière migration, très utile en phase de mise au point (attention à ce que le script de migration le gère bien)
* *rake db:migrate:reset* -> détruit puis recrée toutes les bases et applique toutes les migrations (non conseillé)
* *rake db:reset* -> détruit les bases et les recrée en utilisant schema.rb (mieux !) Inclut l'appel à db:seed
* *rake db:test:prepare* -> prépare la db de test en clonant la db courante. Inclut db:seed (vraiment ??) (existe aussi *rake db:test:clone_structure* qui n'effectue pas le seed)

Note : si le seed ne s'exécute pas en environnement de test :
```ruby
RAILS_ENV=test bundle exec rake db:seed
```

### Ajouter des contraintes (index)
Tout d'abord, créer une migration manuelle :
```ruby
rails generate migration add_SQL_controls
```
Puis suivre les instructions ici : http://railstutorial.org/chapters/modeling-and-viewing-users-one#sec:uniqueness_validation

### Ajouter ou supprimer une colonne
RoR reconnait les migrations ayant un nom particulier “AddXXXToYYY” ou “RemoveXXXFromYYY” et complète automatiquement le code (à vérifier tout de même !)
```ruby
rails generate migration AddPublishedToPost published:boolean
```
**ATTENTION** si vous supprimez une colonne, mais que vous souhaitez récupérer son contenu (renommage, mise dans une table à part), modifiez bien le script de migration avant de faire *db:migrate*

## Vue
### Layouts
Par défaut, c'est le layout "application.html.erb" qui est utilisé. Si un layout est créé avec le nom d'un contrôleur, alors il sera automatiquement utilisé pour ce contrôleur. Sinon, il existe des méthodes pour forcer le layout, depuis routes.rb ou depuis le contrôleur.

Il est possible également d'utiliser des layouts imbriqués.
* http://jacqueschirag.wordpress.com/2007/08/02/rails-layout-and-nested-layout-basics/
* http://nested-layouts.rubyforge.org/


### flash messages
Rien à voir avec la technologie flash.
* http://guides.rubyonrails.org/action_controller_overview.html#the-flash
* http://rubypond.com/blog/useful-flash-messages-in-rails
* http://ryandaigle.com/articles/2009/12/20/what-s-new-in-edge-rails-set-flash-in-redirect_to
* ...
Envoyer un message flash :
```ruby
flash[:error] = "blah blah..."
```
ou encore mieux, pour une liste :
```ruby
elem.errors.each do |error|
   flash[:error] += error
end
```

Attention ! Le flash est affiché pour la requête suivante, qui arrive immédiatement si on appelle redirect_to. Mais si on continue à exécuter le contrôleur, alors il faut utiliser
```ruby
flash.now[:error] = ...
```

### Génération d'éléments
http://api.rubyonrails.org/classes/ActionView/Helpers/AssetTagHelper.html
#### stylesheet
Par défaut,
```ruby
<%= stylesheet_link_tag :all %>
```
Génère des appels à tous les fichiers immédiatement à la racine de '/stylesheets'. Si certaines feuilles ne sont pas immédiatement à la racine, il faut ajouter des appels particuliers :
```ruby
<%= stylesheet_link_tag "mystyles" %>
<%= stylesheet_link_tag 'blueprint/screen', :media => 'screen, projection' %>
```
Rails peut aussi automatiquement fusionner les feuilles de style pour gagner du temps de connexion.

Tous les détails : http://api.rubyonrails.org/classes/ActionView/Helpers/AssetTagHelper.html#method-i-stylesheet_link_tag

### Autres
* http://api.rubyonrails.org/classes/ActionView/Partials.html
* http://api.rubyonrails.org/classes/ActionView/Helpers/AssetTagHelper.html#method-i-image_path
* http://api.rubyonrails.org/classes/ActionView/Helpers/UrlHelper.html
* http://glu.ttono.us/articles/2006/03/21/rails-for-designers
* http://jacqueschirag.wordpress.com/2007/08/02/rails-layout-and-nested-layout-basics/
* http://stackoverflow.com/questions/704687/rails-sub-controllers
*

## Contrôleur
### REST
Pas si simple : *"It is relatively hard to find a clean, basic and printed explanation of how REST works with Rails"* (Nick) (. Voir [[REST]], [[hypermedia]], [[HATEOAS]].

Liens intéressants :
* Nick (à lire dans l'ordre, les suivants corrigeant parfois les précédents)
  * http://nicksda.apotomo.de/2010/10/rails-misapprehensions-crud-is-not-rest/
  * http://nicksda.apotomo.de/2010/12/rails-misapprehensions-rest-is-more-than-get-post-put-and-delete/
  * http://nicksda.apotomo.de/2010/12/rails-misapprehensions-understanding-restful-put-and-post/
  * http://nicksda.apotomo.de/2011/04/rails-misapprehensions-the-hardest-thing-about-rest-is-working-with-representations/
*

Outils utiles :
* apparemment l'outil ultime : [[restfulie]] https://github.com/caelum/restfulie/wiki/ruby_server_generic_controller
* un peu vieux ? https://github.com/josevalim/inherited_resources/
* ...

**Note** : À propos de "respond_to" dans une méthode de contrôleur : respond_to n'est qu'une sorte de switch pas clair. Il ne fait rien en lui-même. Par contre, à l'intérieur des sélecteurs de format, on peut faire ce que l'on veut :
```ruby
def show
   @discussion = Discussion.find(params[:id])
   respond_to do |format|

      	# special, non-standard formats :
      	format.gexf # show.gexf.erb

      	format.csv do
      	   render :text => "Soon there will be a csv here" # see http://guides.rubyonrails.org/layouts_and_rendering.html#using-render
      	end

      	# leave those one to restfulie
      	format.xml  { respond_with @discussion }
      	format.json { respond_with @discussion }
    end
end
```
voir aussi http://www.tokumine.com/2009/09/13/how-does-respond_to-work-in-the-rails-controllers et http://info.michael-simons.eu/2007/08/06/rails-respond_to-method/

### ActionMailer
http://www.dizzy.co.uk/ruby_on_rails/cheatsheets/action-mailer

## Boîte à outils
### XML
http://www.xml.com/pub/a/2005/11/02/rest-on-rails.html

### Modules & plugins couramment utilisés

#### gemfile
http://stackoverflow.com/questions/4151495/should-gemfile-lock-be-included-in-gitignore

#### [[Active scaffold]]
Voir [[Active scaffold]]

## Avancé

### Veille techno
http://railsrumble.com/

### Multi-tâche
La concurrence (threads, background, etc.) n'est pas triviale en rails. Il y a plusieurs choses :
* traitements concurrents (plusieurs threads) à l'intérieur d'une requête
* traitement de plusieurs requêtes en même temps
* goulets d'étranglement : base de donnée avec un nombre de connexions limitées.

À l'heure actuelle, rails possède la capacité d'utiliser les threads et est supposé thread-safe. Le driver MySQL est supposé être concurrent (voir réglage du pool dans la dbconfig.yml) et ActiveRecord aussi. Par contre, le traitement concurrent de requêtes n'est pas activé par défaut.

Donc en pratique, il n'y a de traitements concurrents que si le codeur en utilise. Par défaut, il n'y en a pas.

Voir aussi les fibres :
* http://oldmoe.blogspot.com/2008/08/ruby-fibers-vs-ruby-threads.html
* http://pragdave.blogs.pragprog.com/pragdave/2007/12/pipelines-using.html

Lectures intéressantes :
* http://bibwild.wordpress.com/2009/02/11/rails-threading-nightmare/
* http://m.onkey.org/thread-safety-for-your-rails
* http://www.igvita.com/2008/11/13/concurrency-is-a-myth-in-ruby/
* ...

À analyser : fonctionnalité de fichiers .pid : http://stackoverflow.com/questions/3800562/missing-pid-file-when-using-a-process-manager-to-start-delayed-job
### Configuration
Normalement, les commandes :
```ruby
allow_concurrency=true
config.threadsafe!
```
n'ont jamais à être utilisées. La première est normalement inutile à l'heure actuelle, et la deuxième active le traitement concurrent des requêtes, ce qui n'est pas recommandé car cela nécessite beaucoup de précautions de codage.

### Optimisation

#### eager loading
http://wiki.rubyonrails.org/howtos/db-relationships/eager-loading

### Débug
http://guides.rubyonrails.org/debugging_rails_applications.html

### [[rake]]
To see all the Rake tasks available, run
```ruby
rake -T
```
Pour ajouter des tâches rake : http://railscasts.com/episodes/66-custom-rake-tasks

## Divers

### La commande rails
On peut utiliser des raccourcis :
* s = server
* c = console
* g = generate

#### console
Mode sandbox dispo :
```ruby
rails console --sandbox
```
Choisir un environnement :
```ruby
rails console test
```

### Templates
http://m.onkey.org/rails-templates

### Logs
* http://stackoverflow.com/questions/1154484/logging-in-ruby-on-rails
* http://maintainablesoftware.com/articles/rails_logging_tips
* ...

### Inflections

### Divers
http://railsforum.com/viewtopic.php?id=1042

## Problèmes rencontrés
### NoMethodError: undefined method `unscoped' for nil:NilClass
Ne surtout pas faire n'importe quoi avec les classes héritées d'ActiveRecord. Notamment surtout pas de initialize, cf. http://blog.dalethatcher.com/2008/03/rails-dont-override-initialize-on.html

### dynamic constant assignment
Ruby traite les variables différemment suivant la manière dont elles sont nommées. Ici, vous avez sans doute utilisé une majuscule comme première lettre, Ruby la traite donc comme une constante. Et Ruby refuse qu'une constante soit initialisée depuis une fonction.

### in `create_has_many_reflection': undefined method `assert_valid_keys' for...
Se produit quand on touche aux relations entre classes ActiveRecord. En fait, il ne faut pas mettre plusieurs associations sur une même ligne, par exemple :
```ruby
has_many :discussions, :posts # No no no !
```
cf. http://www.ruby-forum.com/topic/52462

### ActiveScaffold::ReverseAssociationRequired
Se produit quand on touche aux relations entre classes ActiveRecord. Il fait référence à une relation qui n'est pas bien déclarée des deux côtés. Si l'erreur n'est pas évidente, alors il faut aller regarder du côté des *foreign_key* ou d'autres trucs spéciaux. Peut aussi être lié à un problème d'inflexions, cf. ci-dessous :

### Data / Datas / Datum
Ce problème extrêmement traître se produit quand RoR essaie de mettre au singulier une classe qui y est déjà et qui finit par "-ta". En effet, les règles d'inflexion de RoR donnent :
* Mise au pluriel : data => datas
* Mise au singulier : data => datum
Mais attention ! Si cela se produit, il est plus que vraisemblable que l'erreur vienne de vous : n'avez-vous pas utilisé un singulier là où il aurait fallu un pluriel ? Ceci est une mauvaise solution :<br />
<s>Pour corriger cela, il faut mettre une exception pour le singulier dans initializers/inflexions :
```ruby
inflect.singular 'PostMetaData', 'PostMetaData' # for special case (ActiveScaffold ?) when RoR try to singularize a singular</s>
```
voir http://blog.luckyus.net/2009/02/03/rails-inflection-of-metadata-and-data/

### NoMethodError: undefined method 'xxx' for nil:NilClass
Il ne faut pas chercher très loin. Malgré l'extrême complexité de ce que vous étiez en train de faire, il s'agit juste d'un appel de méthode sur un objet nul. Si si, vérifiez ;-)

### require 'truc' échoue
Tout d'abord, qu'entend-on par "échoue" ? Si require retourne 'false', tout va bien, c'est juste que le fichier a déjà été inclus auparavant.

Par contre, si le require lance une exception, il faut :
1. lancer [[irb]] et tenter le require. S'il échoue dans les même conditions, vérifier l'installation de la gemme ou l'emplacement du fichier (chemin d'include)
1. si le require réussit dans irb mais échoue dans rails, alors c'est que la gemme n'est pas déclarée dans l'application rails (gemfile). Rails 3 a un système de protection contre les inclusions de gemmes non déclarées. Il faut alors mettre à jour le Gemfile.

### You have already activated XXX but your Gemfile requires XXX
Problème de gemmes malfichues qui ont leurs propres dépendances : http://stackoverflow.com/questions/4484378/rails-3-cucumber-problem-already-activated-builder-3-0-0-but-your-gemfile-r

### La stacktrace n'est pas claire et semble incomplète
Rails supprime certains éléments de la stacktrace, notamment ceux de rails en supposant que l'erreur vient forcément du code utilisateur. Pour changer (temporairement) ce fonctionnement, décommenter une ligne dans *initializers/backtrace_silencers.rb*

http://notso.silent-e.com/category/programming/ruby-on-rails/

### rails Mysql2::Error: MySQL server has gone away
* http://workingwithrails.com/forums/4-ask-a-rails-expert/topics/924-mysql-error-mysql-server-has-gone-away
* http://stackoverflow.com/questions/100631/mysql-server-has-gone-away-with-rails/1175186#1175186
* http://groups.google.com/group/beanstalk-talk/browse_thread/thread/020b82517708c776

### (Affichage) mes pages ont un style totalement différent sans que le code n'aie changé !
Vos pages ont-elles la même adresse racine ? par exe : *server.org/* est différent de *server.org/resource/* Si ce n'est pas le cas, alors attention aux liens relatifs ! Utilisez-vous bien les méthodes de rails ? Il est préférable de les utiliser plutôt que de référencer les ressources à la main, précisément pour éviter ce genre de problèmes. Exemple
* Bien
```ruby
<%= stylesheet_link_tag 'blueprint/screen', :media => 'screen, projection' %>
```
* Mal !!!! Le fichier n'est plus chargé dès que la racine change !
```ruby
<link rel="stylesheet" href="stylesheets/blueprint/screen.css" type="text/css" media="screen, projection">