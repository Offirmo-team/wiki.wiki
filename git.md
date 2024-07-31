***git*** est un outil de [[gestion de configuration]] (ou [[SCM]]). Voir aussi [[github]], [[braid]], [[SVN]], [[Mercurial]], [[ClearCase]], [[CVS]]...

## liens rapides
* http://justinhileman.info/article/git-pretty/full/
![justinhileman-git-pretty](https://cloud.githubusercontent.com/assets/603503/11169480/d8a3014c-8bb9-11e5-9dd6-a1788c2d193c.png)

Commandes les plus utiles :
```bash
git clone --recursive ...

git status --untracked-files

git stash save --include-untracked "WIP"

CURRENT_BRANCH=`git rev-parse --abbrev-ref HEAD`; git checkout master; git pull; git checkout $CURRENT_BRANCH; git fetch origin master; git rebase origin/master

LAST_COMMIT_AUTHOR=`git log -1 --pretty=format:'%an'`
echo "LAST_COMMIT_AUTHOR:" $LAST_COMMIT_AUTHOR

CURRENT_BRANCH=`git rev-parse --abbrev-ref HEAD`
echo "CURRENT_BRANCH:" $CURRENT_BRANCH

git reset --hard HEAD^
```

## Introduction

General sur gconf (+++) http://tom.preston-werner.com/2009/05/19/the-git-parable.html

Intro graphique https://girliemac.com/blog/2017/12/26/git-purr/

Cours interactif
* http://pcottle.github.io/learnGitBranching/

Tutoriels :
* https://guides.github.com/introduction/flow/
* http://www.kernel.org/pub/software/scm/git/docs/gittutorial.html
* http://justinhileman.info/article/required-git-reading/

Références :
* bon http://think-like-a-git.net/
* http://www.kernel.org/pub/software/scm/git/docs/
* http://www.kernel.org/pub/software/scm/git/docs/user-manual.html
* cheat sheet http://cdn.dzone.com/sites/all/files/refcardz/rc094-010d-git_2.pdf

Autres sources :
* http://git-scm.com/documentation
* http://polywww.in2p3.fr/~gaycken/Calice/Software/my_git_workflow.html
* http://crypto.stanford.edu/~blynn/gitmagic/

Advocacy
* http://www.peterlundgren.com/blog/on-gits-shortcomings/
* (sécurité) http://mikegerwitz.com/papers/git-horror-story.html


## sécurité
Attention critique !

* failles (lien à retrouver)
* https://github.com/awslabs/git-secrets


## bonnes pratiques
* https://github.com/commitizen/conventional-commit-types
* https://github.com/commitizen
* https://github.com/conventional-changelog

## Utilisation générale

### spécifier son user/email
Config globale :
```bash
git config --global user.name "Offirmo"
git config --global user.email "offirmo.net@gmail.com"
```
ou bien pour le ***dépôt en cours en fonction de l'emplacement*** (cf. http://www.thebuzzmedia.com/git-tip-git-config-user-name-and-user-email-for-local-not-global-config/)
```bash
git config user.name "Offirmo"
git config user.email "offirmo.net@gmail.com"
```
Pour vérifier :
```bash
echo "Current git account :"
echo "   `git config --get user.name` (`git config --get user.email`)"
```

### Double config boulot / perso
* https://gist.github.com/jexchan/2351996
* http://superuser.com/questions/272465/using-multiple-ssh-public-keys
```
[remote "origin"]
	url = git@offirmo.github.com:Offirmo/offirmo-monorepo.git
	fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
	remote = origin
	merge = refs/heads/master
[user]
	email = offirmo.net@gmail.com
	name = Offirmo
[github]
	user = Offirmo
[color]
	ui = auto
[push]
	default = simple
```

### config en général
Une Configuration Git Aux Petits Oignons http://www.git-attitude.fr/2013/04/03/configuration-git

```bash
[color]
	ui = auto
[user]
	name = Offirmo
	email = offirmo.net@gmail.com
[github]
	user = Offirmo
[push]
	default = simple
[pager]
	diff = diff-so-fancy | less --tabs=2 -RFX
	show = diff-so-fancy | less --tabs=2 -RFX
```
et `npm install -g 

### Utiliser un dépôt existant
Commencer par récupérer le dépôt, par exemple :
```bash
git clone --recursive  git@github.com:Offirmo/html_tests.git
```
* Il peut y avoir un pb de clé SSH, voir http://help.github.com/mac-key-setup/
* *--recursive* cf. http://stackoverflow.com/questions/3796927/how-to-git-clone-including-submodules

Ensuite, on peut lister les branches présentes sur le serveur
```bash
git branch -r
```

Et choisir une branche et créez en une instance locale, cf. https://stackoverflow.com/a/48137430/587407
```bash
git fetch <origin name> <remote branch name>:<local branch name>

```
Et enfin, créez votre propre branche sur la base de celle-ci
```bash
git checkout <local branch name > (local branch name should the name that you given fetching)
```

## Utilisation locale

### Mettre à jour le local depuis un distant
```bash
git pull
```

### Modifier des fichiers
Archi-classique : git add/rm/mv

### Divers
Accepter de nombreux delete : http://stackoverflow.com/questions/492558/removing-multiple-files-from-a-git-repo-that-have-already-been-deleted-from-disk
```bash
git ls-files --deleted -z | xargs -0 git rm 
```

### Annuler des modifications

#### Avant commit
Pour revenir à la dernière version commitée :
```bash
git reset
```
Pour restaurer un fichier unique :
```bash
git checkout --force <fichier>
```

#### Après commit
C'est très casse-pieds...
...

## Utilisation distante
### Mettre à jour le distant depuis le local
```bash
git push
```

### Créer une branche sur le repo
Si vous voulez envoyer votre nouvelle branche 'toto' sur le repo, faites ;
```bash
git push origin toto
```

## Utilisation usuelle

### Récupérer le minimum nécessaire
Pour développer, vous n'avez besoin que de la branche de dev courante. Il faut la récupérer depuis le repo maître.
```bash
git checkout -b v0_dev origin/v0_dev
```

### Commencer un développement
* Se placer dans la branche de dev
```bash
git checkout v0_dev
```
* Récupérer les dernières modifs
```bash
git pull
```
* partir en branche dédiée
```bash
git checkout -b v0_dev_YEJ
```

### Finir un développement
* Tout mettre au propre, et vérifier que *git status* indique
```bash
nothing to commit (working directory clean)
```
* Repasser en branche de dev
```bash
git checkout v0_dev
```
* Récupérer la dernière version (au cas où)
```bash
git pull
```
* merger
```bash
git merge v0_dev_YEJ
```
* Pousser
```bash
git push
```

### Taguer
http://aralbalkan.com/1905/  http://git-scm.com/book/en/Git-Basics-Tagging
```bash
git tag -a v0.9.1 -m 'version 0.9.1'
git push --tags
```

### nettoyer un repo
effacer tous les fichiers ignorés: https://stackoverflow.com/a/42185640/587407
```bash
git clean -ffdx -n.  <-- -n = show but don't do it
git clean -ffdx
```
untracked: https://koukia.ca/how-to-remove-local-untracked-files-from-the-current-git-branch-571c6ce9b6b1


### stash
https://www.kernel.org/pub/software/scm/git/docs/git-stash.html

```bash
git stash
git stash pop
git stash save --include-untracked "un gros boulot"
```

```bash
git stash apply
git stash list
git stash drop <...>
```

## Bonnes pratiques

### nommage branches / commit
* http://stackoverflow.com/questions/273695/git-branch-naming-best-practices
* une opinion http://www.guyroutledge.co.uk/blog/git-branch-naming-conventions/
* http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html
* +++ https://github.com/angular/angular.js/blob/master/CONTRIBUTING.md#-git-commit-guidelines


## Avancé

### signer ses commits
https://enkipro.com//insight/56c47fef0b57870600f41d6a

### rebasage interactif
* https://robots.thoughtbot.com/autosquashing-git-commits
* https://robots.thoughtbot.com/git-interactive-rebase-squash-amend-rewriting-history

### Couleur
On peut activer de la couleur dans le résultat des commandes git : http://scie.nti.st/2007/5/2/colors-in-git

### Sous-modules
* http://www.kernel.org/pub/software/scm/git/docs/git-submodule.html
* http://www.kernel.org/pub/software/scm/git/docs/user-manual.html#submodules
* http://git-scm.com/book/en/Git-Tools-Submodules

Ajouter un nouveau sous-module :

1. lancer la commande d'ajout de sous-module, ex. : <code>git submodule add git@github.com:Offirmo/generic_store.js.git incubator/generic_store.js</code>
2. faire <code>git status</code> -> le dossier racine du sous-module apparait comme "new"
3. commiter
4. c'est bon, ne ***jamais rien mettre dans le dossier*** (pas besoin de .gitkeep), laisser submodule s'en charger.

Récupérer les sous-modules :
* se fait auto si on utilise
```bash
git clone --recursive
```
* Et si on a oublié, alors
```bash
git submodules init
git submodules update
```

Supprimer un sous module ? Ce n'a pas l'air d'être prévu dans git submodule. Il faut donc le faire à la main (gore) : http://www.hackido.com/2009/01/quick-tip-remove-git-submodule.html et https://git.wiki.kernel.org/index.php/GitSubmoduleTutorial

1. effacer la référence au sous-module dans .gitmodules
1. effacer la référence au sous-module dans .git/config
1. effacer les infos git du sous-module dans .git/modules
1. effacer le dossier du sous-module avec git rm --cached


### Gestion des branches
* http://www.git-attitude.fr/2014/05/04/bien-utiliser-git-merge-et-rebase/
* http://nvie.com/posts/a-successful-git-branching-model/ + http://justinhileman.info/article/changing-history/

![justinhileman-git-flow](https://cloud.githubusercontent.com/assets/603503/11169476/c96e7580-8bb9-11e5-8421-17dc51caf2d6.png)

http://www.kernel.org/pub/software/scm/git/docs/git-branch.html
* partir en branche
```bash
git branch crazy-experiment
```
* liste des branches locales (rappel)
```bash
git branch
```
* liste des branches distantes (rappel)
```bash
git branch -r
```
* Passer en branche existante
```bash
git checkout <branch>
```
* destruction d'une branche
```bash
git branch -d toto
```
* récupérer localement une branche distante
```bash
git branch --track origin/toto
```

### Merge
* Simuler un merge : pas encore trouvé comment faire mais on peut au moins dire de ne pas merger si pas fast forward :
```bash
git merge branche_xyz --ff-only
```
* github : merger depuis un fork ou ancêtre
 * http://stackoverflow.com/questions/1123344/merging-between-forks-in-github
 * http://stackoverflow.com/questions/1405030/using-git-how-can-i-selectively-pull-merge-changes-from-anothers-fork

### Nettoyage
```bash
git remote prune origin   https://coderwall.com/p/eis0ba/remove-a-thousand-stale-remote-branches-on-git
git branch --merged | grep -v "^\*\\|main|master" | xargs -n 1 git branch -d   http://stevenharman.net/git-clean-delete-already-merged-branches
git gc
```
nettoie et optimise quelques trucs. Par contre attention à
```bash
git clean
```
car celui-là efface les fichiers non gérés en conf.

### gitattributes
* http://davidlaing.com/2012/09/19/customise-your-gitattributes-to-become-a-git-ninja/

### bisect
http://webchick.net/node/99

### outils
http://www.producthunt.com/anujadhiya/collections/all-things-github
* docker wf automation https://shipway.io/
* stars https://app.astralapp.com/dashboard


### divers
https://medium.com/@porteneuve/30-git-cli-options-you-should-know-about-15423e8771df

## Problèmes rencontrés

### security
https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository

### Résoudre tous les problèmes
* Oh shit, git! http://ohshitgit.com/
* http://justinhileman.info/article/git-pretty/full/
![justinhileman-git-pretty](https://cloud.githubusercontent.com/assets/603503/11169480/d8a3014c-8bb9-11e5-9dd6-a1788c2d193c.png)

### clé SSH
Il peut y avoir un pb de clé SSH, voir http://help.github.com/mac-key-setup/

### Informations utilisateur
```bash
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

If the identity used for this commit is wrong, you can fix it with:

    git commit --amend --author='Your Name <you@example.com>'
```

Vérifier ses infos :
```bash
git config --get user.name
git config --get user.email
```

## Divers
git + [[mercurial]] : https://sites.google.com/a/waveprotocol.org/wave-protocol/code/tutorials/git-mercurial-howto

Il y a des commandes git peu documentées. Voir la liste complète ici :http://www.kernel.org/pub/software/scm/git/docs/

https://coderwall.com/p/hvfvva