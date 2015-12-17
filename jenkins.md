Outil d' [[intégration continue]]. Voir aussi [[Travis]], [[Java]]


## Introduction

* Site officiel : http://jenkins-ci.org/
* Doc https://wiki.jenkins-ci.org
* Liste des plugins https://wiki.jenkins-ci.org/display/JENKINS/Plugins
* téléchargement manuel des plugins http://updates.jenkins-ci.org/download/plugins/

Best practices
* https://wiki.jenkins-ci.org/display/JENKINS/Jenkins+Best+Practices
* ++ http://fr.slideshare.net/andrewbayer/7-habits-of-highly-effective-jenkins-users


## Installation
Prérequis :
* JRE 1.6+ (voir aussi [[Java]])
```bash
wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | apt-key add -
echo "deb http://pkg.jenkins-ci.org/debian binary/" > /etc/apt/sources.list.d/jenkins.list
sudo apt-get install jenkins
```

Voir :
* https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu
* https://www.digitalocean.com/community/tutorials/how-to-install-and-use-jenkins-on-ubuntu-12-04
* http://blog.pascal-martin.fr/post/integration-continue-jenkins-installation-configuration

```bash
$JENKINS_HOME = /var/lib/jenkins ?
sudo /etc/init.d/jenkins stop
sudo /etc/init.d/jenkins start
```

### backup
plugin thinBackup https://wiki.jenkins-ci.org/display/JENKINS/thinBackup
* ce plugin a sa propre entrée dans "manage jenkins"
* sauvegard périodiquement dans (au choix)


### Esclaves
assez simple, il faut juste un java d'installé et un accès ssh


## Fonctionnement

### Contexte d'exécution

Jenkins s'exécute sous un user dédié, souvent 'jenkins'. Pour vérifier :

```bash
less /etc/init.d/jenkins
sudo cat /etc/sysconfig/jenkins
```

Le home jenkins n'est PAS dans /home, mais souvent dans "/var/lib/jenkins". Pour vérifier :

```bash
cat /etc/passwd | grep jenkins
```

Les variables d'environnement sont à configurer manuellement :

```bash
cat .bashrc
cat .profile
cat /etc/profile
cat /etc/bash.bashrc
```


## Utilisation

### projet node
http://strongloop.com/strongblog/roll-your-own-node-js-ci-server-with-jenkins-part-1/

### construire automatiquement toutes les branches, sur création et modification
se fait en cochant bien le plugin SCM git :
![config_jenkins_git](https://cloud.githubusercontent.com/assets/603503/11169492/f9780d36-8bb9-11e5-9540-333897b4604b.png)

## Avancé

### Plugins
* ChuckNorris Plugin https://wiki.jenkins-ci.org/display/JENKINS/ChuckNorris+Plugin
* pre-scm-buildstep https://wiki.jenkins-ci.org/display/JENKINS/pre-scm-buildstep
* Green Balls
* xvfb https://wiki.jenkins-ci.org/display/JENKINS/Xvfb+Plugin http://en.wikipedia.org/wiki/Xvfb
* https://wiki.jenkins-ci.org/display/JENKINS/Configuration+Slicing+Plugin
* Git
  * https://wiki.jenkins-ci.org/display/JENKINS/Git+Parameter+Plugin

### API
Récup version http://stackoverflow.com/a/23761138/587407
```bash
wget --server-response 'localhost:8080/api' 2>&1 | awk '/X-Jenkins:/ {print $2}'
```

### master / slave
assez facile, même pas besoin de jenkins

https://wiki.jenkins-ci.org/display/JENKINS/Step+by+step+guide+to+set+up+master+and+slave+machines


### job pipeline
Intro
* https://wiki.jenkins-ci.org/display/JENKINS/Splitting+a+big+job+into+smaller+jobs
* http://blog.akquinet.de/2011/11/09/building-pipelines-by-linking-jenkins-jobs/

Plugins
* ++ build flow https://wiki.jenkins-ci.org/display/JENKINS/Build+Flow+Plugin
  * Note : dépend de *buildgraph-view* qui dépend de *parameterized-trigger*
* Conditional BuildStep Plugin https://wiki.jenkins-ci.org/display/JENKINS/Conditional+BuildStep+Plugin
  * note : dépend de *run-condition*
* Clone Workspace SCM Plugin https://wiki.jenkins-ci.org/display/JENKINS/Clone+Workspace+SCM+Plugin
* Copy Artifact Plugin https://wiki.jenkins-ci.org/display/JENKINS/Copy+Artifact+Plugin
* backup config to git https://wiki.jenkins-ci.org/display/JENKINS/SCM+Sync+configuration+plugin

Créer un flow : new item "Build Flow"

Exemples de flow :
```bash
// output values
out.println 'Triggered Parameters Map:'
out.println params
out.println 'Build Object Properties:'
build.properties.each { out.println "$it.key -> $it.value" }

build( "test-branch-unit", branch: params["branch"])
```

```bash
parallel (
   {
       build( "test-branch-unit", branch: params["branch"])
   },
   {
       retry 2, {
           build( "test-branch-e2e-chrome", branch: params["branch"])
       }
   },
   {
       retry 2, {
           build( "test-branch-e2e-firefox", branch: params["branch"])
       }
   }
)
```


## problèmes rencontrés
* par défaut, les logs sont dans `/var/log/jenkins/jenkins.log` (vérifier les droits si necessaire)
* le war est dans `/usr/lib/jenkins/jenkins.war`

```bash
sudo /etc/init.d/jenkins status
sudo /etc/init.d/jenkins restart
tail -f /var/log/jenkins/jenkins.log
ll /var/run/jenkins.pid
ps -ef | grep java
```


## À trier
* http://meekrosoft.wordpress.com/2010/06/02/continuous-code-coverage-with-gcc-googletest-and-hudson/

Free hosted jenkins :
* openshift !
* bitnami http://bitnami.com/stack/jenkins/cloud
* pacific host http://www.pacifichost.com/jenkins-hosting/