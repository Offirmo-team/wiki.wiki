Voir aussi [[Ruby]], [[RoR]], [[git]], [[rspec]]

## Préparation
Effectuer la [[préparation d'un environnement de développement RoR]].

Puis installez la gemme "rails", nécessaire à la création :
```ruby
gem install rails
```

## Création
### template
Lors de la création, il est possible de donner à la commande "rails" un fichier "template" contenant de multiples traitements à effectuer après la création. On peut par exemple modifier certains fichiers ou créer la structure du modèle. Cela permet aussi de centraliser de nombreuses bonnes pratiques.

***On va donc utiliser un fichier template***

Comme notre template est complexe, on va la subdiviser en plusieurs fichiers, le tout se trouvant dans un dossier dédié.


### Nommage de l'application
Un aspect agaçant dans rails est que le nom que l'on donne à l'application lors de la création, bien que peu important dans la pratique, est utilisé dans quelques fichiers de configuration. Si on veut pouvoir faire des diffs de fichiers standards entre deux applis rails, c'est embêtant. Il y a une solution toute bête, il suffit de créer un alias "Current" au nom de l'application. Ainsi, dans le code, au lieu d'avoir :
```ruby
MonAppli::Application
```
on utilisera
```ruby
Current::Application
```

***MAIS*** pour tirer le maximum de profit de cette technique, il est nécessaire de **créer l'application avec le nom "Current"** puis de renommer le dossier et de changer *application.rb* (si on veut)

***On va donc utiliser la commande rails avec le nom "Current"***

### Création
```ruby
rails new current -d mysql -T -m templates/template.rb
```
Options :
* -d mysql :
* -T : ne génère pas de tests unitaires standards. On utilisera rspec à la place.
* -m template.rb : execute le fichier template à la fin pour effectuer une post-install

## Ajustements
### Configuration de RoR
Voir http://guides.rubyonrails.org/configuring.html
* Application.rb
  * Timezone (vraiment utile ?) Faire *rake time:zones:all* puis configurer
* Par environnement
  * Activation du multi-threading pour l'environnement de production
* Initializers
  * session store (cookies ou base de donnée ?)
  * ...

### spork
Non compatible de base avec rails 3, nécessite petits hacks