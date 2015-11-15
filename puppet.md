**puppet** est un outil de déploiement automatique de serveurs. Sa particularité est d'être orienté modèle, ce n'est pas un script mais une "déclaration".

Pour utiliser puppet directement sur une nouvel machine, voir la page dédiée [[amorçage d'une machine avec puppet]].

site officiel : http://www.puppetlabs.com/puppet

## Introduction
**puppet** est supposé offrir la capacité d'installer, de configurer et de maintenir à jour de nombreux serveurs automatiquement. De plus, comme puppet gère la sécurité et contient un serveur de fichier, on a la possibilité d'installer des fichiers de conf. sensibles (contenant des mots de passe) automatiquement, seulement sur les machines concernées.

Par exemple, dans la configuration puppet, on va déclarer que la machine
* *nomrpg.com* est un :
  * *serveur nomrpg*, qui lui-même est un :
    * *serveur wt*
    * *avec rmagick*
    * *avec igraph*
    * *avec le repository git nomrpg à jour*

Ensuite, on ordonne à puppet de "vérifier que chaque classe est bien appliquée au serveur et de faire en sorte qu'elle le soit si ce n'est pas le cas".

La subtilité étant que chaque classe doit :
1. décrire quels fichiers, packages et configuration mettre en place = l'état attendu
1. décrire si nécessaire des commandes à exécuter pour mettre le serveur dans cet état
1. détecter automatiquement l'état existant pour ne pas réinstaller ou réexécuter à chaque fois.

**puppet** s'utilise de la même manière que [[git]] : un exécutable unique (*puppet*) et une première option pour indiquer l'outil précis (*puppet master*, *puppet agent* par exemple). La liste des outils est disponible ici : http://docs.puppetlabs.com/guides/tools.html

**puppet**, de par sa nature déclarative, est légèrement difficile à maîtriser au début. C'est un paradigme à comprendre. Il y a ensuite d'autres difficultés liées aux dépendances. Au total, bien que puissant, puppet est un outil complexe, qui ne devient intéressant que s'il y a beaucoup d'installations à faire.

### Documentation
La doc puppet (http://docs.puppetlabs.com/index.html) est un peu mal organisée. Il y a de nombreuses pages, chacune ne traitant que quelques aspects. Il est donc souvent difficile de trouver dans quelle page est l'explication d'un point précis. Le plus simple est alors d'aller consulter les pages de références auto générées ici : http://docs.puppetlabs.com/#generated-references mais elles n'ont pas toujours le maximum d'explications.

Pages de références les plus utiles :
* Langage : http://docs.puppetlabs.com/guides/language_guide.html
* Types : http://docs.puppetlabs.com/references/stable/type.html
* defined types (avancé) : http://docs.puppetlabs.com/learning/definedtypes.html
* ...

Autres pages utiles :
* Une introduction : http://docs.puppetlabs.com/guides/introduction.html
* Manpages : http://docs.puppetlabs.com/man/
* FAQ : http://docs.puppetlabs.com/guides/faq.html

Tutoriels :
* http://docs.puppetlabs.com/learning/
* http://bitfieldconsulting.com/puppet-tutorial

## Sécurité
La sécurité puppet est basé sur :
* des certificats : un machine cliente devra être autorisée et faire signer un certificat par le serveur
* des permissions : un machine cliente ne verra que la configuration qui la concerne, et pas celle des autres machines.

De plus, le contenu dynamique des classes est exécuté sur le serveur.

Il y a par contre un risque de race condition sur certains fichiers. Par exemple, si puppet télécharge un script avant de l'exécuter avec les droits sudo, il faut faire attention à un risque de réécriture du fichier entre les deux (en plus de la provenance du script, évidemment).

## Installation
On va décrire les principales étapes de l'installation. Pour info, la doc officielle est ici : http://docs.puppetlabs.com/guides/installation.html

### [[fully qualified domain name]]
Les machines, aussi bien clientes que serveur, doivent avoir un [[fqdn]] avant de pouvoir utiliser puppet. Voir la page dédiée pour vérifier qu'il est disponible et le régler si nécessaire.

### package
Le package puppet disponible par défaut sous ubuntu 10.04 est bien trop vieux. On va utiliser un backports, comme expliqué ici : http://bitfieldconsulting.com/puppet-tutorial-2

Il faut d'abord installer un paquet pour avoir la commande géniale add-apt-repository
```puppet
sudo apt-get install python-software-properties
```

Puis rien de plus simple :
```puppet
sudo add-apt-repository ppa:mathiaz/puppet-backports
sudo apt-get update
sudo apt-get install puppet
```
On vérifie la version
```puppet
puppet --version
```
qui doit être >= 2.6.3

En serveur, il y a besoin de créer des utilisateurs et groupes. Ce sera fait automatiquement au premier lancement avec une option spéciale *--mkusers* :
```puppet
sudo puppet master --mkusers --debug --verbose --no-daemonize
```
puis stopper.

Il faut ensuite créer une configuration, voir section suivante.

### Configuration
Voir http://docs.puppetlabs.com/guides/configuring.html

puppet s'attend à trouver sa configuration dans */etc/puppet*. Une configuration de base y est placée à l'installation. Ce dossier a la structure suivante :
* */etc/puppet* :
  * *puppet.conf* : fichier de configuration principal, divisé en plusieurs sections
  * *namespaceauth.conf* [optionel]
  * *fileserver.conf* [optionel] : déclaration du serveur de fichiers. (voir plus loin)
  * *auth.conf* [optionel]
  * *manifests* :
    * *site.pp* as the primary manifest
    * ...
  * *modules* :
    * ...
  * *templates* :
    * ...

Le fichier *puppet.conf* contient plusieurs sections :

Voir toutes les options disponibles avec leurs valeurs par défaut :
```puppet
puppet --genconfig > genconfig.txt
```

Serveur de fichiers : http://docs.puppetlabs.com/guides/file_serving.html

they document the current state of all resource attributes which have been marked as auditable with the audit metaparameter. (The most recent cached catalog is used to determine which resource attributes are auditable.)

### Lancement du serveur
Le serveur va répondre aux clients en TCP : ne pas oublier d'ouvrir un port, le 8140 par défaut.

* Lancement normal
```puppet
sudo puppet master --mkusers
```
* Lancement débug
```puppet
sudo puppet master --debug --verbose --no-daemonize
```
Manpage de puppet master : http://docs.puppetlabs.com/man/master.html



## Utilisation
puppet étant un outil déclaratif et non impératif, la seule "utilisation" de puppet consistera à lui dire "vérifie que la configuration est conforme". Tout l'art étant de déclarer correctement cette configuration voulue et le moyen de l'atteindre le cas échéant.

* Style guide : http://docs.puppetlabs.com/guides/style_guide.html
* Best practices : http://projects.puppetlabs.com/projects/1/wiki/Puppet_Best_Practice

Pour mettre au point la configuration, le mieux est d'utiliser directement sur la mêm machine [http://docs.puppetlabs.com/man/apply.html *puppet apply*] :
```puppet
cd /srv/www/puppet/
puppet apply --debug --verbose manifests/site.pp --modulepath=modules
```

Core ressources types : http://docs.puppetlabs.com/learning/ral.html#the-core-resource-types
* notify
* file
* package
* service
* exec
* cron
* user
* group
Doc détaillée pour chacun en faisant :
```puppet
puppet describe -s (type)
```

### Modules
Il va de soi qu'il faut tout déclarer sous forme de modules réutilisables.

### Base

#### Ordre
Il est évident que certains éléments dépendent d'autres et qu'il y a un ordre d'installation. Puppet fournit des moyens d'ordonner explicitement l'installation des ressources, mais cela devient fastidieux quand on en a un grand nombre. On peut alors utiliser les "run stages". Documentation :
* http://docs.puppetlabs.com/guides/language_guide.html#resource-collections (faire défiler jusqu'à "run stage")
* http://docs.puppetlabs.com/references/stable/metaparameter.html (faire défiler jusqu'à 'stage')

Les run stages sont à définir manuellement. On choisit l'ordre suivant
1. first
1. bootstrap
1. apt
1. main (stage par défaut)
1. last


fully qualified domain name


#### Trifecta
Le "trifecta" correspond à un pattern package/file/service, trois éléments qui vont souvent ensemble et qui se nécessitent mutuellement. Un exemple de base avec [[ssh]] : d'abord le package *ssh', puis un fichier de configuration */etc/ssh/sshd_config* doit être présent suite à l'installation du package, puis le service *ssh* doit tourner, toujours suite à l'installation du package, et ce service dépend du fichier de configuration et doit être relancé à chaque modification de celui-ci.
```puppet
class ssh
{
	package
	{
		'ssh':
			ensure => latest; # this package is very well tested and security-critical, we *must* use 'latest'
	} # package

	file
	{
		'ssh-config-file':
			path    => '/etc/ssh/sshd_config',
			require => Package['ssh'];
	} # file

	service
	{
		'ssh':
			ensure     => running,
			enable     => true,
			subscribe  => File['ssh-config-file'],
			hasrestart => true,
	} # service

} # class ssh

```

#### Ressource et références
Dans l'exemple ci-dessus, on voit un élément important de la syntaxe puppet :
```puppet
package
	{
		'ssh':
			ensure => latest; # this package is very well tested and security-critical, we *must* use 'latest'
	} # package
```
l'écriture "*package*" (tout en minuscules) est une déclaration de ressource, ici nommée "ssh". Puis, dans la déclaration du fichier, on voit à nouveau un *package* :
```puppet
file
	{
		'ssh-config-file':
			path    => '/etc/ssh/sshd_config',
			require => Package['ssh'];
	} # file
```
Ici, "*Package*" est écrit avec une majuscule, cela indique une *référence* vers un package déjà déclaré et nommé "ssh". Puppet ne nécessite pas que les déclarations soient faite dans l'ordre, on aurait pu déclarer le package après le fichier.

Un cas à part : la déclaration de valeurs par défaut pour un certain type de ressources :
Defaults :
```puppet
Exec { path => '/usr/bin:/bin:/usr/sbin:/sbin' }
exec { 'echo this works': }
exec { 'echo this works too': }
```


#### Grouper des ressources similaires
Améliore la lisibilité.

```puppet
service { 'sshd':
  require => File['sshdconfig', 'sshconfig', 'authorized_keys']
}
```

```puppet
resource { 'baz':
       require  => [ Package['foo'], File['bar'] ],
   }
```

```puppet
file { [ 'foo', 'bar', 'foobar' ]:
       owner => root,
       group => root,
       mode  => 600,
       ;
   }
```

### Exemples d'éléments courants
...

#### notify
```puppet
notify
{
   hello-world:
      message => "Hello world !";
}
```

#### file
***ATTENTION à l'option creates***, elle ne fait pas que déclarer la présence d'un fichier !
```puppet
file
{
  'ssh-config-file':
    path    => '/etc/ssh/sshd_config',
    require => Package['ssh'],
    ;
} # file
```

```puppet
file
{
  "$offirmo_web_server::params::www_dir":
    ensure => directory,
    group  => 'www-data',
    mode   => 'g+r',
    recurse => true,
    ;
} # file
```

```puppet
file
{
  "$offirmo_web_server::params::www_dir":
    ensure   => directory,
    owner => root,
    group => root,
    mode     => '755',
    ;
} # file
```

Depuis un modèle :
```puppet
file
{
  'wordpress-archive':
    path   => "${wordpress_server::params::wordpress_archive_path}",
    source => "puppet:///modules/wordpress_server/${wordpress_server::params::wordpress_archive}",
    ensure => present,
    notify => [ Exec[ "ensure-wordpress-template" ] ],
    ;
}
```
Template :
```puppet
file
{
  $config_path:
    # REM : this template needs $email, $password
    content => template("ssmtp_powered/ssmtp.conf.gmail.erb"),
    mode    => '640', # to prevent other accounts from reading the password
    replace => yes, # overwrite the default
    require => [ Package[ 'ssmtp' ] ],
    ;
}
```

#### exec
```puppet
exec
{
  'network-stop':
    command => 'sudo /etc/init.d/networking stop',
    unless => ["test -f $vmxnet_semaphore_file"],
    require => Exec['open-vm-dkms', 'open-vm-tools'];
}
```

### defined resources
avec require/unless + timeout de sécurité
```puppet
define rvm_powered::exec($user, $cmd, $arg = *, $timeout = 60, $unless_ = *, $require_ = *)
{
   exec
   {
      "rvm-exec-$name":
         command   => "/bin/su --login $user /usr/local/rvm/bin/rvm $cmd $arg",
         logoutput => true,
         timeout   => $timeout,
   }
   if $require_ {	Exec["rvm-exec-$name"] { require +> $require_ } }
   if $unless_  {	Exec["rvm-exec-$name"] { unless  +> $unless_ } }
}
```

## Avancé

### Conseils
Une grosse config puppet peut vite devenir compliquée...
1. Utiliser les 'stages' avec précaution. Puppet n'a pas l'air d'être capable de changer une ressource non stagée de 'stage' si c'est nécessaire. Par exemple, si puppet rencontre une ressource X, il va la placer dans le stage par défaut 'main'. Si juste après il rencontre une ressource du stage 'apt' (avant main) qui a besoin de X, il ne va pas pouvoir déplacer X dans ou avant le stage 'apt', et va signaler une erreur de dépendance en boucle... Une solution est alors de pré-déclarer la dépendance avec un stage explicite, mais c'est gore.
1. Bien réfléchir aux dépendances, et ne les mettre que si et seulement si elles sont nécessaires, et avec le bon type : require, include, class, notify...
1. Ne pas oublier que notify crée automatiquement une dépendance *inverse*. Par exemple, si B notifie A, alors A dépend de B. (c'est logique en fait)

### Exécution conditionelle
Plusieurs méthodes.
* 1
```puppet
exec { "/bin/echo root >> /usr/lib/cron/cron.allow":
  path => "/usr/bin:/usr/sbin:/bin",
  unless => "grep root /usr/lib/cron/cron.allow 2>/dev/null"
}
```
* 2
```puppet
...
```
* 3
```puppet
if !$is_virtual
{
   err("It looks like this system is not virtualized. This class is for virtualized (vmware) systems only.")
}
elsif $virtual != 'vmware'
{
   err("It looks like this system is not a vmware virtual machine (virtual = $virtual). This class is for vmware virtualized systems only.")
}
else
{
   ...
```

### Utiliser n'importe quelle fonction de ruby
Grâce à l'inline templating, comme montré ici : http://groups.google.com/group/puppet-users/browse_thread/thread/b413277cd3e08787
```puppet
$temp = '1,2,3,4'
$val = inline_template(<%= temp.split(',')[0] %>)
```

### Modules et chemin de recherche
Il est nettement préférable de décrire toute sa configuration puppet via des modules.

* modules : http://forge.puppetlabs.com/
* module tool : https://github.com/puppetlabs/puppet-module-tool

#### Nommage des modules
Le nommage des modules est légèrement subtils. Par exemple, on pourrait naturellement nommer un module qui installe git ***git***. Mais ce n'est pas sémantique, puisqu'un module est supposé désigner une classe que l'on applique à une machine. Or on ne peut pas dire
* *machine1 is a(n) git*
Cela n'a pas de sens. Je propose donc le nommage suivant dans ce cas :
* *machine1 is a(n) git**-powered** [machine]*
* *machine1 is a(n) [machine] **with-**git*
Pour ma part, j'ai choisi d'utiliser le suffixe *-powered*.

### héritage

There are other ways to use inheritance. In Puppet 0.23.1 and higher, it’s possible to add values to resource parameters using the ‘+>’ (‘plusignment’) operator:
```puppet
   class apache {
       service { 'apache': require => Package['httpd'] }
   }
```

```puppet
   class apache-ssl inherits apache {
       # host certificate is required for SSL to function
       Service[apache] { require +> File['apache.pem'] }
   }
```

Parameterised Classes

In Puppet release 2.6.0 and later, classes are extended to allow the passing of parameters into classes.

To create a class with parameters you can now specify:

```puppet
class apache($version) {
     ... class contents ...
   }
```

Lancement du client ("agent") :
* Lancement normal
```puppet
puppet agent xxx
```
* Lancement débug
```puppet
puppet agent  --server=localhost --debug --verbose --no-daemonize --disable
```
Manpage de puppet agent : http://docs.puppetlabs.com/man/agent.html

* **Note** en débug, voir aussi *puppet apply*
* par défaut, le client se connecte au serveur nommé "puppet", qui doit donc être soit
** outrepassé avec l'option --server
  * déclaré en temps que host (http://docs.puppetlabs.com/guides/configuring.html#configure-dns-optional)
  * déclaré en temps que CNAME (idem)

By default, puppet agent is set not to listen to HTTP requests. To enable this you must set listen = true in the puppet.conf or pass --listen true to puppet agent when starting. Due to a known bug in the 2.6.x releases of Puppet, puppet agent will not start with listen = true unless a namespaceauth.conf file ex

If pluginsync is enabled in a given node’s configuration, custom plugins stored on the Puppet Master server are transferred to it automatically.

graph=true in the [agent] section of your nodes



http://docs.puppetlabs.com/guides/installing_dashboard.html

Modèles avancés :
* https://github.com/jamtur01/hudson-ec2-build/tree/master/developerbootstrap/

### Différence entre class et include
...

### debconf pré-seeding
http://blogs.cae.tntech.edu/mwr/2008/02/05/stupid-puppet-trick-agreeing-to-the-sun-java-license-with-debconf-preseeds-and-puppet/

## Utiles

### noop
*noop* est un meta-paramètre qui permet de désactiver facilement une ressource sans avoir à la commenter.
```puppet
noop :Boolean flag indicating whether work should actually be done. Valid values are true, false.

```

## À trier
```puppet
puppet inspect
```
* https://github.com/rodjek/puppet-lint
* https://github.com/rodjek/rspec-puppet
```puppet
pupper doc
```
* http://docs.puppetlabs.com/guides/virtual_resources.html
* http://docs.puppetlabs.com/guides/exported_resources.html
* http://docs.puppetlabs.com/guides/environment.html
* http://docs.puppetlabs.com/guides/templating.html

Exemples :
* http://forge.puppetlabs.com/users/puppetlabs
* https://github.com/jamtur01/hudson-ec2-build/tree/master/developerbootstrap/
* http://forge.puppetlabs.com/ghoneycutt/puppet
* http://projects.puppetlabs.com/projects/puppet/wiki/Patterns
*

## Problèmes rencontrés
Voir aussi :
* http://docs.puppetlabs.com/guides/troubleshooting.html
* http://bitcube.co.uk/content/puppet-errors-explained

### No title provided and "Rvm_powered::Exec[]" is not a valid resource reference
Arrive quand on utilise un nom incorrect pour une ressource. Une erreur classique dans les noms est de mal utiliser une variable. Exemple :
```puppet
"$username-rvm-multi-user-activate":
```
devrait être écrit
```puppet
"${username}-rvm-multi-user-activate":
```

### warning: require is a metaparam; this value will inherit to all contained resources
Vous avez utilisé $require comme nom de paramètre pour une classe ou une ressource. Il vaut mieux éviter d'utiliser ce mot réservé.

### déclaration de classe avec des :: non acceptée
Il suffit de mettre le nom de la classe entre quotes, comme ceci :
```puppet
class
{
  'rvm_powered::ruby::mri':
    ;
}
```

### Duplicate definition: ... is already defined in file ...
Deux cas :
1. le conflit est reporté comme venant de deux fichiers différents :
  * si les deux ont besoin d'une même ressource, essayer de l'abstraire dans une classe pour pouvoir faire un require, par exemple une class *with_tool::*
  *
1. le conflit est reporté comme venant du même fichier, même emplacement :
  * c'est vraisemblablement qu'un include est fait avant un appel par classe. Vérifier l'ordre des déclarations de classe.
  * cela peut vernir aussi d'une *defined resource* qui déclare une ressource unique. Si deux defined resources sont déclarées, alors il y a doublon. Utiliser un require et déclarer la ressource partagée à un seul endroit.

### Found dependency cycles in the following relationships
Le problème n°1 quand la config commence à devenir grande. Assez dur à diagnostiquer. Conseils :
* préférer les *include* aux *require* ;
* nettoyer les classes avec le minimum de dépendances, au plus près des besoins et si et seulement si la dépendance est réelle et directe ;
* désactiver les classes dans nodes, appliquer la conf et réactiver les classes petit à petit
* attention aux dépendances cachées ! Par exemple, si un *exec* doit s'exécuter dans un dossier et que ce dossier est défini en ressource quelque part, alors une dépendance est automatiquement créée ! De même pour un *user*. Mais le cas le plus traître reste les *notify*, qui créent une dépendance inverse non évidente.
* si vous utilisez des *stages*, les classes avec stages doivent être définies en premier ! Car j'ai l'impression que les dépendances ne peuvent pas changer de stages une fois qu'elles ont été lues. Donc si une classe avec stage a besoin d'une dépendance déjà rencontrée sans stage ne peut pas "avancer" son installation...

### Problème de certificats
Les problèmes les plus fréquents :
* Une machine a été effacée mais elle avait un ancien certificat sur le serveur : il suffit d'effacer le certificat de cette machine sur le serveur :
```puppet
sudo puppet cert --clean ubuntuserver2.vm.local
```
* Les machines ont des heures trop éloignées, ce qui empêche la validation des certificats :
```puppet
sudo date 060209592011.00
```

En désespoir de cause, on peut supprimer tous les certificats sur le client et le serveur pour repartir à zéro, mais attention, tous les autres clients existant du serveur seront oubliés !
```puppet
sudo rm -r /var/lib/puppet/ssl
rm -r .puppet
```

### No source module metadata provided for ...
Supprimer metadata.json

### info: Could not find file_metadata for ...
Problèmes de récupération de fichier via le fileserver ? Ai déjà vu deux problèmes :
* le fichier est-il lisible par puppet ? Vérifier les droits d'accès.
* ne vous êtes-vous pas trompé de nom de fichier ? Vérifiez quel fichier est demandé exactement.

### Puppet::Parser::AST::Resource failed with error ArgumentError: Invalid resource type class at ...
Vous êtes en train d'utiliser un *defined type* en tant que classe. Un define s'utilise comme ceci :
```puppet
samba::server::serving_share_for
{
   'offirmo_dev_4':
      folder => '/srv/dev',
      ...
```

### Syntax error at 'mysql::user'; expected '}' at ...
Attention aux defined type qui sont subtils à utiliser. Pour une dépendance dans un module, il faut mettre une majuscule au type, comme expliqué ici : http://docs.puppetlabs.com/learning/definedtypes.html#resource-references-and-namespaced-types