Ensemble de libs pour le [[Cplusplus]]. http://www.boost.org/

## Introduction
* Les libs : http://www.boost.org/doc/libs/
*

## Utilisation
Libs usuelles
* state machine : ?
  * http://stackoverflow.com/questions/4275602/boost-statechart-vs-meta-state-machine
* date time :
  * http://www.boost.org/doc/libs/1_50_0/doc/html/date_time/posix_time.html#date_time.posix_time.ptime_class
* ...

## Recompilation

### Prérequis
http://www.richelbilderbeek.nl/CppInstallErrorBzlibHnoSuchFileOrDirectory.htm
```c++
sudo apt-get install libbz2-dev
```

### Récupérer boost
```c++
wget http://sourceforge.net/projects/boost/files/boost/1.48.0/boost_1_48_0.tar.bz2/download
mv download boost_1_48_0.tar.bz2
tar --bzip2 -xf boost_1_48_0.tar.bz2
ou bien : tar -jxvf boost_1_48_0.tar.bz2
mkdir boost_build
cd boost_1_48_0
```
ou bien
```c++
svn co http://svn.boost.org/svn/boost/trunk boost_trunk
mkdir boost_build
cd boost_trunk
```

### Librairies supplémentaires
http://mytechnotebook.wordpress.com/2011/01/04/how-to-build-and-install-boost-log/

### compilation
Puis suivre les instructions données ici : http://www.boost.org/doc/libs/1_48_0/more/getting_started/unix-variants.html#easy-build-and-install et ici http://stackoverflow.com/questions/2887707/how-to-build-boost-with-c0x-support pour activer C++ 0x
```c++
./bootstrap.sh --with-libraries=all --prefix=/srv/dev/tools/gcc44
```
puis, suivant les instructions indiquées : (version débug, compil dans un autre dossier)
```c++
./b2 install --prefix=/srv/dev/tools/gcc44 --build-dir=../boost_build
```
ou
```c++
./b2 install --prefix=/srv/dev/tools/gcc44 --build-dir=../boost_build variant=debug
```

## Problèmes rencontrés

### abimé l'install par défaut de boost
```c++
sudo apt-get install --reinstall libboost-all-dev
```

### libboost_date_time-mt.so.1.52.0: could not read symbols: Invalid operation
Il maque une dépendance à la lib concernée, cette dépendance étant actuellement résolue <indirectement>. Il faut la déclarer explicitement (mieux).

Attention deux modifs nécessaires dans le fichier cmake :
```c++
find_libs
add_libs