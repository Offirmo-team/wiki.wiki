Voir aussi [[environnement de développement C++ avancé]], [[gcc]], [[STL]], [[C]], [[C sharp]], [[programmation]], [[valgrind]], [[make]], [[doxygen]]... Autres languages: [[Javascript]], [[Java]], [[Rust]]...

## Introduction
Home https://isocpp.org/
* +++ https://github.com/isocpp/CppCoreGuidelines
* C++ Tips of the Week https://abseil.io/tips/
* C++ 2017 https://jfbastien.github.io/what-is-cpp17/#/
* C++ 2011 : Voir page dédiée [[C++ 2011]].
* C++ Core Guidelines : https://isocpp.org/blog/2015/09/bjarne-stroustrup-announces-cpp-core-guidelines

### Tutoriels
* http://www.cplusplus.com/doc/tutorial/
  * j'en suis à http://www.cplusplus.com/doc/tutorial/classes/

### Références
* http://en.cppreference.com/w/cpp

### best practices
* HHVM Coding Conventions https://github.com/facebook/hhvm/blob/master/hphp/doc/coding-conventions.md
* Google C++ Style Guide https://google.github.io/styleguide/cppguide.html
* C++ Developer Guide https://abseil.io/docs/cpp/

### Livres
* http://stackoverflow.com/questions/388242/the-definitive-c-book-guide-and-list
* http://cpp.developpez.com/livres/?page=livresLangage#L2744070033
* http://conception.developpez.com/livres/?page=livresProc#L9782744023279

### Advocacy
* -- https://developers.slashdot.org/story/18/07/07/0342201/is-c-a-really-terrible-language
* http://chrismdp.github.com/2012/01/why-i-switched-from-ruby-back-to-c-plus-plus/
* http://chrismdp.github.com/2012/01/switching-sol-trader-from-ruby-to-c-plus-plus-one-week-on/
  * http://dannorth.net/2010/08/30/introducing-deliberate-discovery/
* -- https://developers.slashdot.org/story/17/11/27/039226/why-esr-hates-c-respects-java-and-thinks-go-but-not-rust-will-replace-c
* -- 2019 https://developers.slashdot.org/story/19/04/21/2049259/why-modern-c-still-isnt-as-safe-as-memory-safe-languages-like-rust-and-swift

### Divers
Web frameworks C++ :
* http://stackoverflow.com/questions/480233/are-there-any-web-frameworks-for-compiled-languages-like-c
* http://stackoverflow.com/questions/298113/how-can-i-implement-a-restful-webservice-using-c
* http://code.google.com/p/ffead-cpp/

http://www.informit.com/promotions/promotion.aspx?promo=136685

Intéressants :
* +++ [LLVM](https://en.wikipedia.org/wiki/LLVM) https://llvm.org/
* http://cpp.developpez.com/redaction/data/pages/rubrique/cpp/gotw/index/
* wikipédia : http://en.wikipedia.org/wiki/C%2B%2B
* https://github.com/google/re2

## C++ 20xy
http://snip.ly/lh0rj#http://meetingcpp.com/index.php/br/items/cpp-in-2016.html
{{À migrer}}

Voir aussi [[C++]], [[gcc]], [[clang]].

### Introduction

### Fonctionnalités

#### intégration de boost
* std::shared_ptr cf. http://stackoverflow.com/questions/6322245/should-i-switch-from-using-boostshared-ptr-to-stdshared-ptr

### à trier
* http://fr.slideshare.net/adankevich/c11-15621074
* http://www.aristeia.com/C++11.html
* http://www.artima.com/samples/cpp11NotesSample.pdf
* http://en.wikipedia.org/wiki/C%2B%2B11
* http://www2.research.att.com/~bs/C++0xFAQ.html

Disponibilité :
* [[gcc]] : http://gcc.gnu.org/projects/cxx0x.html
* [[clang]] : http://clang.llvm.org/cxx_status.html#cxx0x
* divers : http://www.aristeia.com/C++11/C++11FeatureAvailability.htm

Divers
* http://stackoverflow.com/questions/7879630/using-c0x-in-xcode-4-2-project-via-cmake
* http://stackoverflow.com/questions/4850473/pretty-print-c-stl-containers
* http://stackoverflow.com/questions/2887707/how-to-build-boost-with-c0x-support
* http://stackoverflow.com/questions/1252841/what-are-concepts
* http://stackoverflow.com/questions/137812/whats-your-favorite-c0x-feature
* http://stackoverflow.com/questions/4782757/rule-of-three-becomes-rule-of-five-with-c11
*

## Installation

### gcc
```c++
sudo aptitude install build-essential
```

### communs
```c++
sudo aptitude install colormake
sudo aptitude install valgrind
```

## Utilisation

### Déclaration / Implémentation
{| class="wikitable" align="center"
|-
! scope=col | Element
! scope=col | à mettre dans la déclaration
! scope=col | à mettre dans l'implémentation
|-
! scope=row | Valeurs par défaut
| oui
| **non**
|-
! scope=row | const (method)
| oui
| oui
|-
! scope=row | static method of a class
| oui
| **non**
|}

### Héritage

#### Constructeur
* Appeler le constructeur de la classe mère :
```c++
void Fille() : Mere()
{
   ...
}
```
* attention ! un constructeur de copie doit appeler celui de la classe mère !
* héritage multiple : répéter le "public"
* Destructeurs :
  * *Destructors for a base class are called automatically in the reverse order of constructors.*
  * http://stackoverflow.com/questions/2198379/are-virtual-destructors-inherited
*

#### Accès au parent
* À part les droits, vu : inclusion d'une ancienne version d'un include !

### strings
...

### Calculs mathématiques

#### Not a number
**Attention !** NaN est une valeur très spéciale qui n'est pas utilisable telle quelle dans un test logique. Par exemple, on ne peut pas écrire :
```c++
if (var == NAN) ...
```
Il faut utiliser une fonction dédiée :
```c++
if (isnan(var)) ...
```
Autres fonctions de test :
```c++
isfinite
isinf
isnormal
isunordered
```

#### Nombres flottants
La comparaison nécessite des fonctions particulières, **y compris pour l'égalité** :
```c++

#include <cmath>
a != b : islessgreater(a, b)
a > b  : isgreater(a, b)
isgreaterequal
isless
islessequal
```

### Formatage de la sortie
* http://faculty.cs.niu.edu/~hutchins/csci241/output.htm
* http://arachnoid.com/cpptutor/student3.html

## Librairies

### finance
* http://stackoverflow.com/questions/149033/best-way-to-store-currency-values-in-c
  * https://github.com/vpiotr/decimal_for_cpp

### JSON
?

### async
* http://c-ares.haxx.se/
* https://github.com/joyent/libuv

### IA
Fast Compressed Neural Networks http://fcnn.sourceforge.net/index.html#!

## Divers
* https://github.com/facebook/folly
* http://loki-lib.sourceforge.net/index.php?n=Main.HomePage

## Utilisation avancée

### interfaçage
https://github.com/charto/nbind

### Pointeurs de fonction
Syntaxe très difficile. cf. http://www.devx.com/tips/Tip/13829
```c++
typedef void (*event_handler)(handler_state*);
```

### Templates
Templates :
* http://www.commentcamarche.net/faq/11194-les-templates-en-c
```c++
template<class Action, typename field_type>
void declare_field(Action& a, field_type field, std::string field_name)
{
   ...
```

* http://www.hackcraft.net/cpp/templateInheritance/
* http://floodyberry.wordpress.com/2007/05/17/c-templates-and-class-inheritance/
* http://www.cprogramming.com/tutorial/template_specialization.html
* http://stackoverflow.com/questions/213121/use-class-or-typename-for-template-parameters
* http://stackoverflow.com/questions/4617518/call-non-specialised-template-class-function-from-specialized-template-class-fun
*

### smart pointers
Attention ! Emplacement variable : http://stackoverflow.com/questions/2918202/where-is-shared-ptr
```c++

#include <boost/shared_ptr.hpp>
```
* Liste : http://www.boost.org/doc/libs/1_42_0/libs/smart_ptr/smart_ptr.htm
* Une explication : http://stackoverflow.com/questions/417481/pointers-smart-pointers-or-shared-pointers
* Une autre explication, avec des excellents exemples dont un cas d'erreur : http://wiki.inkscape.org/wiki/index.php/Boost_shared_pointers
* http://onlamp.com/pub/a/onlamp/2006/05/04/smart-pointers.html?page=1
* const : http://stackoverflow.com/questions/2079750/c-smart-pointer-const-correctness
* un complément ? http://www.boost.org/doc/libs/1_50_0/libs/ptr_container/doc/ptr_container.html
* attention auto_ptr vs unique_ptr http://stackoverflow.com/questions/3451099/stdauto-ptr-to-stdunique-ptr

Utilisation :
* déclaration avec assignation immédiate :
```c++
boost::shared_ptr<Foo> foo_ptr(new Foo());
```
* on peut aussi déclarer un shared pointer **sans** assignation immédiate :
```c++
boost::shared_ptr<Foo> foo_ptr;
```
mais un shared pointeur ainsi déclaré ne pointe alors ***sur rien*** ! Il faut lui affecter un pointeur :
```c++
foo_ptr.reset(new Foo());
foo_ptr.reset(existing_foo);
```
***Attention*** si on utilise un pointeur existant, il sera effacé quand le dernier shared pointeur sera libéré, donc attention à ne PLUS utiliser le pointeur brut après.

### exceptions
```c++

#include <exception>

#include <stdexcept>
```

```c++
throw std::logic_error("Can't recognize machine type.");
```

Hiérarchie :
* **std::exception**
  * **logic_error** : Logic errors represent problems in the internal logic of a program; in theory, these are preventable, and even detectable before the program runs (e.g., violations of class invariants).
    * **domain_error** :  Thrown by the library, or by you, to report domain errors (domain in the mathmatical sense).
    * **invalid_argument** : Thrown to report invalid arguments to functions.
    * **length_error** : Thrown when an object is constructed that would exceed its maximum permitted size (e.g., a basic_string instance).
    * **out_of_range** : This represents an argument whose value is not within the expected range (e.g., boundary checks in basic_string).
  * **runtime_error** : Runtime errors represent problems outside the scope of a program; they cannot be easily predicted and can generally only be caught as the program executes.
    * **range_error** : Thrown to indicate range errors in internal computations.
    * **overflow_error** : Thrown to indicate arithmetic overflow.
    * **underflow_error** : Thrown to indicate arithmetic underflow.
* **Mok::Exception**
  * **IncoherentDataException**
  * **DataNotAvailableException**
  * **DataNotRedefinableException**
  * **MissingRequiredDataException**
  * **NotImplementedException**   <-- très utile
  * **UnknownEnumValueException**  <-- très utile dans la clause default des switch case

### préprocesseur
http://www.boost.org/doc/libs/1_46_0/libs/preprocessor/doc/

### autres
http://www.cplusplus.com/reference/std/functional/unary_function/

## outils
* http://programmerworld.net/resources/c_plus/c_tool.php

### analyse statique
* Réflexion :
  * http://www.codeproject.com/Tips/344663/Static-code-analysis
* listes :
  * http://en.wikipedia.org/wiki/List_of_tools_for_static_code_analysis#C.2FC.2B.2B
  * http://stackoverflow.com/questions/141498/what-open-source-c-static-analysis-tools-are-available
  * http://stackoverflow.com/questions/8062624/static-code-analyzer-for-c-in-linux?lq=1
* outils
  * flaw finder : http://www.dwheeler.com/flawfinder/
  * http://clang-analyzer.llvm.org/
  * flexelint
  * intégrés à eclipse :
    * http://includator.com/projects/includator/wiki/Installation

## méthodes
* http://gamesfromwithin.com/a-day-in-the-life
* ...

### Intégration continue
https://wiki.jenkins-ci.org/display/JENKINS/Meet+Jenkins

## Problèmes rencontrés

### Problème R_X86_64_32
Problème de compatibilité entre les systèmes 32 bits et 64 bits.

### Divers et variés
make et gcc ne fonctionnent pas à travers un partage samba !

### undefined reference to vtable
```c++
The solution is to ensure that all virtual methods that are not pure are defined.
Note that a destructor must be defined even if it is declared pure-virtual [class.dtor]/7.
```
cf.http://stackoverflow.com/questions/3065154/undefined-reference-to-vtable
1. Le .cpp est-il bien dans le make ??? (et oui c'est bête...)
1. Toutes les méthodes virtuelles sont-elles bien implémentées (le compilo le dit normalement)
1. ...

### is parsed as a non-type, but instantiation yields a type
Dans les templates. Il faut utiliser typename pour aider le compilateur. http://www.michael-hammer.at/blog/type_or_non-type/

### error: expected constructor, destructor, or type conversion before '...'
Vu avec des templates. Un petit typename pour aider ? (y compris devant le type de retour d'une fonction).

## tests unitaires
voir [[test unitaire]], [[UnitTest++]]

* http://cpptesting.blogspot.com/
* http://check.sourceforge.net/
* http://code.google.com/p/googletest/
* http://meekrosoft.wordpress.com/2009/11/09/unit-testing-c-code-with-the-googletest-framework/
* http://blog.objectmentor.com/articles/2008/02/04/unit-testing-c-and-c-with-ruby-and-rspec



## à trier

Librairie standard : http://www.stlport.org/product.html

Docs :
* \\cmfrfi002\IREXOT\PROJECTS\INFINITY\Documentation\Docs techniques\cpp
* http://www.parashift.com/c++-faq-lite/
* http://bruce-eckel.developpez.com/livres/cpp/ticpp/
* http://cpp.developpez.com/cours/cppavance/
* http://www2.research.att.com/~bs/bs_faq2.html

Références :
* http://www.cplusplus.com/reference/
* http://en.wikipedia.org/wiki/Operators_in_C_and_C%2B%2B
* http://stackoverflow.com/questions/7821315/when-should-i-prefer-non-member-non-friend-functions-to-member-functions

Divers :

* enum within class : http://bytes.com/topic/c/answers/158969-enum-within-class
* utiliser operator= dans le copy constructor : http://msdn.microsoft.com/en-us/magazine/cc163742.aspx
* double constructor emission : http://stackoverflow.com/questions/6921295/dual-emission-of-constructor-symbols
* http://stackoverflow.com/questions/6920917/c-best-parameter-passing-method
* http://stackoverflow.com/questions/6843277/when-should-a-virtual-method-be-pure
* http://stackoverflow.com/questions/6830079/which-method-is-better-for-implementing-get-set
* http://stackoverflow.com/questions/3106110/can-someone-please-explain-move-semantics-to-me
* http://stackoverflow.com/questions/841075/best-c-code-formatter-beautifier
* http://stackoverflow.com/questions/4176328/undefined-behavior-and-sequence-points
* Interfaces "fluides" : http://kafka.fr.free.fr/docs/langage_cpp-html/html/slide_30.html
* formatage de chaînes : http://www.gotw.ca/publications/mill19.htm
* string split : http://stackoverflow.com/questions/236129/how-to-split-a-string-in-c
* http://www.decompile.com/cpp/tips/error_reporting.htm
* http://www.cprogramming.com/c++11/c++11-lambda-closures.html
* http://stackoverflow.com/questions/12715005/add-c0x-support-in-cmake
* http://www.canonware.com/jemalloc/

Fibonacci compile-time

* http://cppquiz.org

Advocacy :
* http://yosefk.com/c++fqa/

Interprêteur d'expressions mathématiques :
* http://www.codeproject.com/Articles/7773/Fast-Mathematical-Expressions-Parser
* http://muparser.sourceforge.net/
* http://code.google.com/p/inkamath/
* http://stackoverflow.com/questions/4071456/opensouce-c-c-math-expression-parser-library
* http://en.wikipedia.org/wiki/GNU_Octave#C.2B.2B_Integration
* http://www.tecgraf.puc-rio.br/~lhf/ftp/lua/#ae
* http://stackoverflow.com/questions/1156572/evaluating-mathematical-expressions-using-lua
* http://stackoverflow.com/questions/670734/c-pointer-to-class-data-member

* cling http://root.cern.ch/drupal/content/cling
* http://cnicholson.net/2009/02/stupid-c-tricks-adventures-in-assert/

## Antisèche
* http://stackoverflow.com/questions/175244/whats-on-your-c-cheatsheet
  * http://www.newty.de/fpt/index.html
  * http://www.aristeia.com/EC3E/TR1_info.html
  * http://www.skill-guru.com/blog/2009/11/22/c-cheat-sheet-1/
  * http://www.skill-guru.com/blog/2009/11/22/c-cheat-sheet-part-2/
  * http://cs.fit.edu/~mmahoney/cse2050/how2cpp.html#furtherreading