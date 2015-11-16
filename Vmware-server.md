**vmware server** est un produit de [[virtualisation]] gratuit et assez simple à utiliser, une fois certains mécanismes appris.

**Note** : Le support est arrêté depuis 30 juin 2011, mais le produit est robuste et fonctionne très bien sous Windows 7 en utilisant les dernières technos VT/X.

## Introduction
* Site officiel : http://www.vmware.com/fr/products/datacenter-virtualization/server/overview.html

## Installation
* Page de téléchargement : https://my.vmware.com/web/vmware/details/server202/dCpiZCVqdGJkZWRq
  * Autre lien de téléchargement : ftp://todo
* exécuter l'installeur en tant qu'administrateur

## Utilisation
* vmware server n'a pas d'interface native. Il est basé sur une appli java servie par un serveur tomcat qui a été installé sur votre machine. Il suffit donc de faire pointer le navigateur ici : https://localhost:8333
* Login / mot de passe : rien à créer, c'est le login/mdp de votre session du système d'exploitation
* ATTENTION pour permettre l'affichage de l'écran de la machine virtuelle, il faut :
  1. que le navigateur aie été lancé ***avec les droits admin***
  1. Avec IE ***32bits*** uniquement
  1. que le plugin de navigateur correspondant soit installé (ce sera proposé automatiquement quand vous tenterez de voir l'écran)

### installation d'un OS hôte
c'est ici que ça se passe : http://blogs.vmware.com/guestosguide/
* [[Finalisations vmware server pour Ubuntu]]
* [[Activation de l'interface réseau host-only de la machine virtuelle]]

## Problèmes rencontrés

### Cannot access virtual machine console. The request timed out.
```bash
Cannot access virtual machine console. The request timed out.

The attempt to acquire a valid session ticket for "UbuntuServer_x86" took longer than expected. If this problem persists, contact your system administrator
```

-> Avez-vous bien lancé votre navigateur avec les droits admin ? Le plugin est-il bien installé et accessible ?

### Accès réseau
En mode "bridge" (le mieux), votre firewall peut parfois faire des siennes ! À étudier.
* VIPRE
  * http://supportforums.sunbeltsoftware.com/messageview.aspx?catid=23&threadid=3869
  * ...