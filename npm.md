Voir aussi [[node.js]], [[module web]], [[grunt]], [[bower]]

### Commandes rapides
```bash
## wherever
npm deprecate <package-name> "<message>"

## in current module's dir
npm publish --access public
npm publish
```


## Introduction
Site officiel https://npmjs.org/
* https://npmjs.org/doc
* https://npmjs.org/doc/README.html

Conseils / meilleures pratiques
* 2013 http://blog.ponyfoo.com/2013/12/14/9-quick-tips-about-npm
* http://dontkry.com/posts/code/modules-the-right-way.html

Advocacy / controversy
* ...


## sécurité

* 2018 compilation https://hackernoon.com/what-if-we-could-verify-npm-packages-c2a319cff758
* rogue `crossenv` https://twitter.com/nzgb/status/892388610896429056
* leftpad
* rogue xxx


## utilisation - création
* voir aussi [[module web]].
* référence: https://docs.npmjs.com/packages-and-modules/contributing-packages-to-the-registry

Checklist:
* [ ] champs package.json
* [ ] README
* [ ] CHANGELOG
* [ ] size-limit
* [ ] dépendence tslib OU BIEN vérif pas besoin
* [ ] badges (attention aux erreurs de copier/coller)
* [ ] whitelist
* [ ] test usage seul (is-npm-module-consumable)
  * [ ] check exposed items
* [ ] **repo propre et pushé!**

### README
* https://coderwall.com/p/iftc1q/centered-text-and-images-in-github-markdown
* https://ourcodeworld.com/articles/read/162/tips-and-tricks-that-you-probably-don-t-know-with-the-github-markdown-in-readme-md-files


### package.json
écrire un package.json pour déclarer ses dépendances :
* 2019 excellente référence des champs https://github.com/stereobooster/package.json
* reférence officielle https://docs.npmjs.com/creating-a-package-json-file https://npmjs.org/doc/files/package.json.html
* http://fredkschott.com/post/2014/02/npm-no-longer-defaults-to-tildes/
* erreurs de conception
  * Attention aux singletons déguisés. npm n'est pas pour l'injection de dépendances ! http://bites.goodeggs.com/posts/commonjs-modules-make-brittle-singletons/

```bash
yarn init
npm init
```

| champ | statut | description |
| --- | :---: | --- |
| `name` | **obligatoire** | … |
| `version` | **obligatoire** | [semantic versioning guidelines](https://docs.npmjs.com/about-semantic-versioning) |
| `author` | *optionnel* | `Offirmo <offirmo.net@gmail.com> (http://example.com)`
| `main` | *optionnel* | supposed to expose old, CJS code |
| `module` | non-standard | should be used to expose a ESM module version of the code. (reference)[https://github.com/rollup/rollup/wiki/pkg.module] ([also](ttps://github.com/rollup/rollup/issues/969))
| `typings` or `types` | non-standard | `"index.d.ts",` [détails](https://github.com/stereobooster/package.json#types)
| `sideEffects` | non-standard | `true | false` [lien](https://github.com/stereobooster/package.json#sideeffects)
| `jsnext:main` | non-standard, deprecated? | Pointe vers code ultra-moderne. use `module` instead? (résumé),[https://shuheikagawa.com/blog/2017/01/05/main-jsnext-main-and-module/] [discussion](https://github.com/rollup/rollup/issues/969), [déprécation](https://github.com/parcel-bundler/parcel/commit/f75941c3cfeb189578e3f2f9579dc9909da1d7c0)

ATTENTION whitelist!
* https://medium.com/@jdxcode/for-the-love-of-god-dont-use-npmignore-f93c08909d8d
* `files: [...]` https://docs.npmjs.com/misc/developers


#### peerDependencies
Subtil. Questions à se poser:
* est-ce que cette dépendence doit absolument être présente en une seule version? Ex. React vs tslib
* est-ce que l'utilisateur final doit avoir conscience de cette dépendence? Car peerDeps nécessite une install manuelle par l'utilisateur final depuis npm 3+
* Utilisé pour les dépendences inversées. Non pas "j'utilise X" mais "je suis un plugin de X"


### badges
Voir [récent](https://www.npmjs.com/package/@offirmo/globalthis-ponyfill)

* https://shields.io/
* https://badgen.net/
* moins bien https://badge.fury.io/for/js


### scripts
* http://blog.keithcirkel.co.uk/how-to-use-npm-as-a-build-tool/
* http://substack.net/task_automation_with_npm_run
* https://www.npmjs.org/doc/misc/npm-scripts.html

Les scripts suivants sont appelables sans "run" :
* "test" et "tst" (alias qui appelle "test") https://docs.npmjs.com/cli/test
* "install", qui **s'ajoute** à l'installation, appelé automatiquement après npm install (alias `post-install`)

```bash
"scripts": {
  "i": "npm install --global grunt-cli bower; npm prune; npm update; bower prune; bower install; bower update;"
}
```

```bash
npm run i
```

### avancé

#### scripts avancés
* https://github.com/mysticatea/npm-run-all

#### version avancées
beta, next (be careful of "latest")
* https://medium.com/@mbostock/prereleases-and-npm-e778fc5e2420
* https://coderwall.com/p/l_7acq/publish-beta-versions-of-npm-modules

#### distribution tags
https://medium.com/greenkeeper-blog/one-simple-trick-for-javascript-package-maintainers-to-avoid-breaking-their-user-s-software-and-to-6edf06dc5617

#### hack
https://github.com/ds300/patch-package


## Utilisation - consommation
* doit-on ajouter node_modules dans git ou pas ? http://www.futurealoof.com/posts/nodemodules-in-git.html

### choix d'un module / évaluation
* http://gittrends.io/
* http://www.packagequality.com/#?package=inversify
* http://node-modules.com/
* https://npms.io/
* http://libscore.com/#libs
* https://stats.js.org/

### installation
```bash
yarn add xxx
yarn add -D xxx@...

npm install   https://www.npmjs.org/doc/cli/npm-install.html
npm update    also install missing package https://www.npmjs.org/doc/cli/npm-update.html
npm prune     https://www.npmjs.org/doc/cli/npm-prune.html
npm prune --production
```

Pointer directement sur github
```bash
"foo": "git://github.com/user/foo.git#commit-ish"
```

### maintenance
```bash
yarn outdated
npm outdated
```

### verrouiller les dépendences

#### yarn !
yarn.lock


#### autres (périmé)
npm shrinkwrap
* https://www.npmjs.org/doc/cli/npm-shrinkwrap.html
* https://npmjs.org/doc/shrinkwrap.html

https://github.com/JamieMason/shrinkpack


## Alternatives

### yarn
https://github.com/yarnpkg/yarn
* doc officielle https://yarnpkg.com/en/docs/cli/
* intro http://blog.npmjs.org/post/151660845210/hello-yarn
* réponse (très honorable !) https://code.facebook.com/posts/1840075619545360/yarn-a-new-package-manager-for-javascript/


```bash
yarn
yarn add  lodash
yarn add --dev  @offirmo/cli-toolbox
yarn upgrade
yarn add jquery --flat --modules-folder yarn_modules
yarn global add create-react-app
yarn self-update 
```


## avancé


### écosystème (?)

### changer le repository
* par défaut :
```bash
https://registry.npmjs.org/
```
* miroir europe http://npmjs.eu/
```bash
http://registry.npmjs.eu/
```
* custom : voir ci-dessous "client relai local"

### licences
https://www.npmjs.org/package/nlf

### divers

#### graphe
* https://github.com/pahen/madge/
* http://npm.broofa.com/



## problèmes rencontrés

### solution générale

1. Effacer la cache npm : https://www.npmjs.org/doc/cli/npm-cache.html
```bash
npm cache clean --force
rm -rf ~/.npm
```

2. Réinstaller un npm stable ; un *npm update -g* a tendance à mettre à jour npm, ce qui n'est pas forcément une bonne idée.
```bash
node      npm
0.10.28   1.4.9
0.10.29   1.4.14
0.11.13   1.4.9
0.10.31   1.4.23
```

```bash
npm install -g npm@x.y.z
```

3. effacer la cache npm-pkgr et autres
```bash
yarn cache clean
rm -rf ~/.yarn-cache
rm -rf ~/.npm-pkgr/
rm -rf ~/.npm_lazy
npm cache clean --force
rm -rf ~/.npm
```

Réinstaller les modules généraux
```bash
npm install -g npm-pkgr npm_lazy
```

###  ERR! Additional logging details can be found in
Voir solution générale.

### publish: not in the npm registry
not logged in!


## à trier

* https://github.com/dylang/npm-check


```bash
npm search xyz
```

```bash
npm install
```

```bash
npm install --global
```

```bash
npm ls
```

```bash
--carefully
```

safe :
```bash
npm config set unsafe-perm false
```

maintenance :
```bash
npm update -g
npm update
npm prune
```

Automatisation
* https://github.com/semantic-release/semantic-release
* https://github.com/bahmutov/next-update
* ...


* *npm-check-updates* https://github.com/tjunnone/npm-check-updates
* vérif des matching de version semver :
```bash
 npm install semver
 ./node_modules/.bin/semver 0.2.0 -r ~0.2
```


## TOSORT
### npm dedupe
https://www.npmjs.org/doc/cli/npm-dedupe.html

### npm link
outil d'aide https://www.npmjs.org/package/npm-workspace

* https://nodesource.com/blog/seven-more-npm-tricks-to-knock-your-wombat-socks-off


#### miroirs
* http://stackoverflow.com/questions/7575627/can-you-host-a-private-repository-for-your-organization-to-use-with-npm
* http://mixu.net/npm_lazy/
* https://github.com/nolanlawson/local-npm
* https://www.npmjs.com/package/npm-lazy-mirror
* https://github.com/rlidwka/sinopia http://thejackalofjavascript.com/maintaining-a-private-npm-registry/

Archi conseillée :
```bash
npm-pkgr
   |
  npm
   |
local registry = lazy_npm
   |
lazy_npm
   |
real registry https://registry.npmjs.org/
```
http://mixu.net/npm_lazy/
```bash
npm install -g npm_lazy
npm_lazy --init > ~/npm_lazy.config.js
npm_lazy --config ~/npm_lazy.config.js  (interactive)
npm config set registry http://localhost:8080/
npm cache clean
```
Rappel en cas de besoin :
```bash
npm config set registry https://registry.npmjs.org/
```

* voir aussi, quand bug corrigés, https://github.com/dominictarr/npmd

#### accélération
* Cache local des node_modules avec symlink https://github.com/vvo/npm-pkgr
* npm-serve https://blog.plaid.com/npmserve/
* outil alternatif http://gugel.io/ied/

