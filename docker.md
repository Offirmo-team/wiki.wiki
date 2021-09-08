Voir aussi [[bash]], [[conteneur]], [[serveur]], [[appli web]], [[vagrant]]

## liens rapides
nettoyage https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes
```bash
docker system prune --all
docker volume prune
```

## Introduction

Concepts
* https://developers.redhat.com/blog/2018/02/22/container-terminology-practical-introduction/
  * image, conteneur
* exposing and publishing ports https://nickjanetakis.com/blog/docker-tip-59-difference-between-exposing-and-publishing-ports
* Dockerfile https://docs.docker.com/engine/reference/builder/
* docker-compose https://docs.docker.com/compose/
* docker machine https://docs.docker.com/machine/overview/
* swarm https://docs.docker.com/engine/swarm/key-concepts/
* micro-containers
  * http://www.iron.io/microcontainers-tiny-portable-containers/
  * https://blog.risingstack.com/minimal-docker-containers-for-node-js/

doc officielle
* https://www.docker.io/
* doc https://docs.docker.com/userguide/
* tuto http://www.docker.com/tryit/#
* repo https://github.com/docker?page=2

Autres
* antisèche https://github.com/wsargent/docker-cheat-sheet
* prêt pour prod ? http://sirupsen.com/production-docker/
* bonne prz en français (juillet 2014) http://linuxfr.org/news/la-folie-docker
* http://www.docker.io/the_whole_story/ and see "use cases"
* http://progrium.com/blog/2013/06/19/dokku-the-smallest-paas-implementation-youve-ever-seen/


Advocacy / backslash
* https://thehftguy.wordpress.com/2016/11/01/docker-in-production-an-history-of-failure/
  * https://patrobinson.github.io/2016/11/05/docker-in-production/

Concurrent ?
* (passé support) https://coreos.com/blog/app-container-and-docker/


## Sécurité
Subtil. D'une manière générale, la machine hôte doit être bien protégée aussi. Virtualisation != conteneurisation.

http://container-solutions.com/docker-security-cheat-sheet/


## Installation

### Mac & Win
* desktop = hidden VM: https://www.docker.com/products/docker-desktop
* ou bien sa machine virtuelle linux
* kitematic https://github.com/docker/kitematic/releases

### Ubuntu
doc officielle https://docs.docker.com/engine/installation/linux/ubuntulinux/



## Comprendre

C'est de la virtualisation légère. Le noyau linux est partagé avec la machine hôte. Preuve : sur une Ubuntu 14 :
```bash
uname --kernel-name; uname --kernel-release; uname --processor
> Linux
> 3.13.0-45-generic
> x86_64
sudo docker run centos:6 uname --kernel-name; uname --kernel-release; uname --processor
> Linux
> 3.13.0-45-generic
> x86_64
```
Donc :
1. ***Il n'est donc pas possible de faire tourner des machines avec des besoins trop différents.***
1. ***l'OS de la machine hôte est important.***

De plus, les fichers ne sont pas persistés, preuve :
```bash
sudo docker run centos:6 cat toto.txt; echo "hello" > toto.txt; cat toto.txt
> cat: toto.txt: No such file or directory
> hello
sudo docker run centos:6 cat toto.txt; echo "hello" > toto.txt; cat toto.txt
> cat: toto.txt: No such file or directory
> hello
```


## Utilisation : général
```bash
sudo docker ps
sudo docker ps -l      <-- --latest
sudo docker images
```


## Utilisation : images
repo officiel https://registry.hub.docker.com/

Une bonne base (mais sécu ?) https://github.com/gliderlabs/docker-alpine

Images officielles https://registry.hub.docker.com/repos/stackbrew/?&s=alphabetical
* https://registry.hub.docker.com/_/jenkins/
* https://registry.hub.docker.com/_/mysql/
Quelques images courantes :
```bash
ubuntu-debootstrap:14.04
gliderlabs/alpine:3.3
ubuntu:14.04
centos:6
```

Récuperer une image (pas obligatoire, elles sont récupérées automatiquement)
```bash
sudo docker pull wordpress#4
```
Lister les images locales :
```bash
sudo docker images
```
Effacer une image
```bash
sudo docker rmi (nom image)
sudo docker rmi -f (nom image)
```
Créer une image à partir d'un conteneur (tournant ou arrêté il y a peu)
```bash
docker commit 9c09acd48a25 fedora-base-with-git
```
Créer une image à partir d'un Dockerfile
```bash
sudo docker build . (chemin du dossier avec le Dockerfile)

```

### Dockerfile
* https://docs.docker.com/reference/builder/
* https://docs.docker.com/articles/dockerfile_best-practices/
...

### avec [[vagrant]]
...

### nettoyage des images
http://jimhoskins.com/2013/07/27/remove-untagged-docker-images.html
```bash
sudo docker rmi $(sudo docker images -q --filter "dangling=true")
```


## Utilisation : conteneurs
https://docs.docker.com/reference/run/

Lancer une **image** = créer un conteneur (attention à la persistence !)
```bash
sudo docker run -t -i ubuntu       bash
sudo docker run -t -i ubuntu:14    bash
```

Lancer une **conteneur**
```bash
sudo docker start <conteneur id>
```

```bash
sudo docker run wordpress --name site01
sudo docker run centos:6 uname --kernel-name && uname --kernel-release && uname --processor
```


Lancer une image en mode démon (Attention, elle doit avoir une commande à exécuter. Soit déjà décrite dans le dockerfile, soit à la main, ex. *sleep 3600*
```bash
 sudo docker run -d ubuntu:14.04 sleep 3600
```
Se connecter à une image en marche
```bash
sudo docker exec -it "id of running container" bash
```
Inspecter une image en marche
```bash

sudo docker logs
sudo docker logs -f nostalgic_morse  <-- à la tail -f
sudo docker top nostalgic_morse

sudo docker inspect nostalgic_morse
sudo docker inspect -f '{{ .NetworkSettings.IPAddress }}' nostalgic_morse

```
Arrêter une image
```bash
sudo docker stop nostalgic_morse
sudo docker restart nostalgic_morse
sudo docker rm -f nostalgic_morse
```

### nettoyage des conteneurs
http://stackoverflow.com/questions/17236796/how-to-remove-old-docker-containers


## Avancé

### microservices / orchestration
* https://www.joyent.com/blog/how-to-dockerize-a-complete-application
* https://www.joyent.com/blog/container-native-discovery
* https://github.com/ahmetalpbalkan/wagl/


### divers
Comment ne plus être root : il suffit, dans le dockerfile :
```bash
## create a user

RUN adduser --disabled-password --gecos * user && adduser user sudo && adduser user root && echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers

USER user

## incredibly, it's not set by docker !
ENV USER user
RUN whoami
```
Après ça, les commandes seront exécutées en tant que user, y compris sur connection avec bash

inspiré de http://www.yegor256.com/2014/08/29/docker-non-root.html

### graphical UI
https://github.com/mviereck/x11docker



## écosystème
http://portainer.io/install.html


## Problèmes rencontrés
Bug docker sur droit des fichiers avec COPY.


## à trier
* http://5pi.de/2015/01/26/monitor-docker-containers-with-prometheus/
* http://cocoahunter.com/2015/01/23/docker-2/
* http://blog.risingstack.com/shipping-node-js-applications-with-docker-and-codeship/
* http://blog.relateiq.com/a-docker-dev-environment-in-24-hours-part-2-of-2/
* http://rancher.com/rancher-os/
* http://phusion.github.io/baseimage-docker/
* https://www.joyent.com/blog/how-to-dockerize-a-complete-application