**delayed_job** est une gemme [[RoR]] permettant d'effectuer facilement des traitements en tâche de fond.


**Attention** : bien que l'on puisse utiliser *delayed_job* tel quel depuis n'importe où, j'émets un avertissement contre son usage abusif, notamment avec l'appel asynchrone. Dans une architecture orientée évènements, ce seraient plutôt les traitements eux mêmes qui décident s'ils doivent/peuvent tourner en tâche de fond, et pas l'appelant, qui n'a pas à présupposer des choses sur les traitements qu'il lance. *À préciser après prototypage*. Voir aussi [[concurrence]].


## Introduction
*delayed_job* permet d'effectuer certains traitements en tâche de fond. Par exemple, si on nouvel utilisateur s'inscrit, on préfère lui envoyer le courriel de bienvenue en tâche de fond plutôt que dans sa requêtes web, pour avoir un temps de réponse le le plus rapide possible.

*delayed_job* fonctionne à partir d'une table en base de donnée. Les tâches à effectuer sont placée dans la base sous forme d'un enregistrement, et les workers pollent la table et "consomment" les tâches à effectuer. Les workers s'exécutent dans un l'environnement rails complet de l'application.

**Attention !** :
* *delayed_job* répond à certaines problématiques, mais pas à toute. Par exemple, il ne faut pas confondre *delayed_job* et *[[event_machine]]*. L'idéal étant d'utiliser la puissance des deux, chacun dans sa partie.
* L'utilisation de delayed_job entraîne une couche de complexité supplémentaire ! Il est possible de faire des boucles infinies de jobs. Il faut très bien gérer la concurrence. Et bien que l'envoi de courriels soit une tâche de choix pour delayed_job, l'utilisation avec les mailers n'est pas triviale.

Site officiel : https://github.com/collectiveidea/delayed_job

### Avancé
Auto-scaling, monitoring, etc.

Note : delayed_job crée et utilise le dossier *tmp/pids*.

## Installation

## Utilisation

### Commande

#### Lancement
Les workers de *delayed_job* ne se lancent pas automatiquement. Il faut les lancer à la main. Deux options :
* en console bloquante (arrêt avec CTRL-C), utile pour le débug
```bash
rake jobs:work
```
* en daemon avec le script dédié :
```bash
RAILS_ENV=production script/delayed_job start
RAILS_ENV=production script/delayed_job stop
```

La commande *script/delayed_job* prend de nombreux paramètres :
```bash
Usage: delayed_job <command> <options> -- <application options>

* where <command> is one of:
  start         start an instance of the application
  stop          stop all instances of the application
  restart       stop all instances and restart them afterwards
  reload        send a SIGHUP to all instances of the application
  run           start the application and stay on top
  zap           set the application to a stopped state
  status        show status (PID) of application instances

* and where <options> may contain several of the following:

    -t, --ontop                      Stay on top (does not daemonize)
    -f, --force                      Force operation
    -n, --no_wait                    Do not wait for processes to stop

Common options:
    -h, --help                       Show this message
        --version                    Show version
```
Autre ?
```bash
Usage: script/delayed_jobs [options] start|stop|restart|run
 -h, --help : Show this message
 The -e/--environment option has been deprecated and has no effect. Use RAILS_ENV and see http://github.com/collectiveidea/delayed_job/issues/#issue/7
--min-priority N : Minimum priority of jobs to run.
--max-priority N : Maximum priority of jobs to run.
-n, --number_of_workers=workers : Number of unique workers to spawn
--pid-dir=DIR : Specifies an alternate directory in which to store the process ids.
-i, --identifier=n : A numeric identifier for the worker.
-m, --monitor : Start monitor process.
--sleep-delay N : Amount of time to sleep when no jobs are found
-p, --prefix NAME : String to be prefixed to worker process names
```
Exemple :
```bash

# Runs two workers in separate processes.
RAILS_ENV=production script/delayed_job -n 2 start
RAILS_ENV=production script/delayed_job stop
```

#### Administration
Pour supprimer tous les jobs en base de donnée :
```bash
rake jobs:clear
```

### depuis rails


## Problèmes rencontrés

### Utilisation en développement
Par défaut, delayed_job ne recharge pas les dépendances en environnement de développement. C'est compréhensible, car que faire si une table de job présente en table correspond à du code supprimé ou avec une API ayant changé ?

Néanmoins, on souhaite une prise en compte "au mieux". Pour cela...

+ affichage des traces d'erreur