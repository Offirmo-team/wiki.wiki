Voir aussi [[git]], [[module web]].

## Introduction
* Très bonne doc https://github.com/tiimgreen/github-cheat-sheet
* http://tom.preston-werner.com/2011/03/29/ten-lessons-from-githubs-first-year.html
* http://stackoverflow.com/questions/11301244/web-api-like-github-rest-api-for-a-personal-git-server-repo-to-enable-git-log
  * http://wiki.eclipse.org/Orion/Server_API/Git_API


## Repo Git
* https://help.github.com/articles/github-flavored-markdown


## Wiki
Fonctions manquantes :
* TOC
* anchors
* section modification
* alias/redirection
* d' [[i18n]]


## Hébergement (Pages)
voir aussi [[jekyll]]

La plupart du temps, utiliser `/docs` pour plus do flexibilité

* themes https://github.com/blog/2464-use-any-theme-with-github-pages
* https://pages.github.com/
* https://help.github.com/categories/github-pages-basics/
* https://help.github.com/articles/further-reading-on-github-pages/
* !!! attention site racine et sites de projets

Custom domain
* concepts
  * verified domain = to do at the org/user level "Verifying your custom domain prevents other GitHub users from using your domain with their repositories" https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages
    * for org https://docs.github.com/en/organizations/managing-organization-settings/verifying-or-approving-a-domain-for-your-organization
  * apex https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages#using-an-apex-domain-for-your-github-pages-site
  * per-account or per-org pages (less flexible) = domain will be used by all repos https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages#using-a-custom-domain-across-multiple-repositories
    utiliser repo special `<account/org>.github.io` https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#types-of-github-pages-sites
  * per-repo https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#configuring-a-subdomain
* https://help.github.com/articles/using-a-custom-domain-with-github-pages/
* aide http://stackoverflow.com/questions/9082499/custom-domain-for-github-project-pages

HTTPS
* https://github.com/blog/2186-https-for-github-pages


outils :
* http://developmentseed.org/blog/2012/june/25/prose-a-content-editor-for-github/


## Contribuer
* https://help.github.com/articles/be-social#pull-requests
* https://github.com/blog/2111-issue-and-pull-request-templates


## Avancé
https://github.audio/

### ribbons
+++ http://tholman.com/github-corners/

### contributing
https://github.com/tylucaskelley/github-templates

### récupérer des commits d'autres forks
Git cherry-pick from another repository  https://coderwall.com/p/sgpksw

### Utiliser plusieurs identités
1. avoir une deuxième paire de clés dans .ssh
1. trafiquer son .git/config

Plusieurs clés :
```bash
-rw-------  1  id_rsa
-rw-r--r--  1  id_rsa.pub
-rw-------  1  id_rsa_offirmo
-rw-r--r--  1  id_rsa_offirmo.pub
```

Puis dans .ssh/config :
```bash
1. pro account
Host pro.github.com
   HostName github.com
   User git
   IdentityFile ~/.ssh/id_rsa
   IdentitiesOnly yes

1. offirmo account
Host offirmo.github.com
   HostName github.com
   User git
   IdentityFile ~/.ssh/id_rsa_offirmo
   IdentitiesOnly yes
```

Trafiquer son git/config :
```bash
[remote "origin"]
	url = git@offirmo.github.com:Offirmo/html_tests.git
	fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
	remote = origin
	merge = refs/heads/master
[submodule "incubator/base-objects.js"]
	url = git@offirmo.github.com:Offirmo/base-objects.js.git
[user]
	name = Offirmo
	email = offirmo.net@gmail.com
[github]
	user = Offirmo
```


## Problèmes rencontrés

### Diagnostic général
```bash
ssh -T git@github.com
Hi Offirmo! You've successfully authenticated, but GitHub does not provide shell access.
```
Tant que ça ne marche pas, pas la peine d'aller plus loin.

### github remote invalid username or password
git a transformé l'url en http au clonage :-(

http://stackoverflow.com/questions/29297154/git-invalid-username-or-password



### error: The requested URL returned error: 403 while accessing https://github.com/Offirmo/offirmo-shell-lib.git/info/refs
solution : http://stackoverflow.com/questions/7438313/pushing-to-git-returning-error-code-403-fatal-http-request-failed
