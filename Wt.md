Site officiel : http://www.webtoolkit.eu/wt/

## Introduction
[[Wt]] est un framework de développement web **orienté widget** en C++.

Documentation :
* Tutoriels :
  * principal : http://www.webtoolkit.eu/wt/doc/tutorial/wt.html
  * dbo : http://www.webtoolkit.eu/wt/doc/tutorial/dbo.html
  * Auth : http://www.webtoolkit.eu/wt/blog/2011/11/14/an_introduction_to_wt__auth/
* Manuel de référence (doxygen) : http://www.webtoolkit.eu/wt/doc/reference/html/index.html dont certaines pages intéressantes :
  * types connus : http://www.webtoolkit.eu/wt/doc/reference/html/structWt_1_1Dbo_1_1sql__value__traits.html
  * http://www.webtoolkit.eu/wt/doc/reference/html/overview.html
  * http://www.webtoolkit.eu/wt/doc/reference/html/group__json.html
  * http://www.webtoolkit.eu/wt/doc/reference/html/group__mail.html
  * http://www.webtoolkit.eu/wt/doc/reference/html/classWt_1_1Auth_1_1Dbo_1_1UserDatabase.html
  * ...
* wiki redmine : http://redmine.emweb.be/projects/wt/wiki

## Installation
```c++
cd /srv/dev/tools/build
git clone http://www.webtoolkit.eu/git/wt.git wt_latest
```
ou
```c++
git clone git://github.com/kdeforche/wt.git wt_latest
```
On va faire une compil out-of-source
```c++
mkdir wt-build
cd wt-build
cmake ../wt_latest
```

ou bien
```c++
cmake -Wdev ../wt_latest -DCMAKE_INSTALL_PREFIX:PATH=/srv/dev/tools/gcc4x
```

Lancer *ccmake* et ajuster les paramètres suivants :
```c++
BOOST_PREFIX -> /srv/dev/tools/gcc47_stuff
DEBUG -> on
CMAKE_INSTALL_PREFIX -> /srv/dev/tools/gcc47_stuff
CONFIGURATION -> /srv/dev/tools/gcc47_stuff/wt/wt_config.xml
```

## Déploiement
* http://redmine.emweb.be/projects/wt/wiki/Fastcgi_on_nginx

## Briques

### signaux
...

### DBO
* comment récupérer le pointeur original d'un dbo ?
```c++
ptr->get()
```
* MySQL ? (à tester) http://sourceforge.net/projects/wtdbomysql/

### i18n
Bien expliqué [http://www.webtoolkit.eu/wt/doc/reference/html/classWt_1_1WMessageResourceBundle.html ici].

## problèmes rencontrés

### undefined reference to `Wt::Dbo::collection<Wt::Dbo::ptr<VirtualWorldInstance> >::collection()'
Il faut inclure :
```c++

#include <Wt/Dbo/Dbo>
namespace dbo = Wt::Dbo;
```
et pas autre chose de moins complet.

### Error: Wt::Dbo::id() called for class C with surrogate key: Wt::Dbo::dbo_traits<C>::surrogateIdField() != 0
Survient quand on essaie d'utiliser un id naturel. Solution trouvée : mettre à jour Wt ^^

### WApplication: WApplication::addMetaHeader() with no effect
à traiter

### WApplication: Deploy-path ends with '/', using /?_= for internal paths
pour débug, pas grave, disparait en vrai déploiement

### Database Is Locked
bug Wt ? sqlite pas multi-thread ? Utiliser WServer::post() ? En cours...

### Les chaînes localisées ne sont pas trouvées
en cours...

## à trier

Avis :
* http://collinhover.com/blog/?tag=wt-web-toolkit
* http://stackoverflow.com/questions/1252201/any-good-c-c-web-toolkit
* http://discuss.joelonsoftware.com/default.asp?biz.5.599655.33
* http://discuss.joelonsoftware.com/default.asp?biz.5.599732.8

Libs :
* libwt.a
* libwtdbo.a
* libwtdbopostgres.a
* libwtdbopostgres.so
* libwtdbo.so
* libwtdbosqlite3.a
* libwtdbosqlite3.so
* libwtext.a
* libwtext.so
* libwthttp.a
* libwthttp.so
* libwt.so