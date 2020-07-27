***G**NU **C**ompiler **C**ollection*, voir aussi [[C]], [[Cplusplus]].

Doc :
* http://gcc.gnu.org/onlinedocs/
* http://www.network-theory.co.uk/docs/gccintro/index.html

## Introduction


### mode debug
* http://stackoverflow.com/questions/6595580/debug-features-on-libstdc-in-linux

#### Librairie standard
* http://gcc.gnu.org/onlinedocs/libstdc++/manual/debug.html
* http://gcc.gnu.org/onlinedocs/libstdc++/manual/bk01pt03ch17s03.html#debug_mode.using.mode
* http://stackoverflow.com/questions/3162513/how-do-i-tell-gcc-or-ld-to-link-against-debug-versions-of-the-standard-c-and-c
* http://stackoverflow.com/questions/8795871/how-to-link-against-debug-versions-of-libc-and-libstdc-in-gcc


*To use the libstdc++ debug mode, compile your application with the compiler flag -D_GLIBCXX_DEBUG. Note that this flag changes the sizes and behavior of standard class templates such as std::vector, and therefore **you can only link code compiled with debug mode and code compiled without debug mode** if no instantiation of a container is passed between the two translation units.*
cf. http://gcc.gnu.org/onlinedocs/libstdc++/manual/abi.html
```bash
_GLIBCXX_CONCEPT_CHECKS
   Undefined by default. Configurable. When defined, performs compile-time checking on certain template instantiations to detect violations of the requirements of the standard. This is described in more detail here.
_GLIBCXX_DEBUG
   Undefined by default. Configurable. When defined, compiles user code using the libstdc++ debug mode.
_GLIBCXX_DEBUG_PEDANTIC
   Undefined by default. Configurable. When defined while compiling with the libstdc++ debug mode, makes the debug mode extremely picky by making the use of libstdc++ extensions and libstdc++-specific behavior into errors.
```

## Utilisation

```bash
-D name
   Predefine name as a macro, with definition 1.
-D name=definition
-U name
   Cancel any previous definition
```

### Options intéressantes
Essayons de lister et d'utiliser les options intéressantes

* Doc : http://gcc.gnu.org/onlinedocs/gcc/Invoking-GCC.html#Invoking-GCC
  * Liste des options : http://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html#Option-Summary
Liste des options intéressantes (dernier passage --[[YEJ|User:YEJ]] 18:11, 20 August 2012 (CEST))
* dialect options
  * -std=c++11
  * -fabi-version=6 (défaut 2, moins bien)
  * -Wctor-dtor-privacy
  * -Wdelete-non-virtual-dtor, -Wnarrowing, -Wreorder -> inclus dans -Wall
  * -Wnoexcept
  * -Wnon-virtual-dtor -> inclus dans -Weffc++
  * -Weffc++
  * -Wstrict-null-sentinel
  * -Wold-style-cast
  * -Woverloaded-virtual
* language independent options
  * -fmessage-length=0
* Warning options :
  * -Werror : Make all warnings into errors.
  * -Werror= : Make the specified warning into an error.
  * -Wpedantic
  * -Wall, -Wextra
  * -Wdouble-promotion
  * -Wformat=2
  * -Winit-self
  * -Wmissing-include-dirs
  * -Wswitch-default, -Wswitch-enum
  * -Wunused (inclus dans Wall)
  * -Wuninitialized (inclus dans Wextra)
  * -Wfloat-equal
  * -Wshadow
  * -Wconversion
  * -Wzero-as-null-pointer-constant
  * -Wuseless-cast
  * -Wlogical-op
  * -Waggregate-return
  * -Wmissing-declarations
  * -Wredundant-decls
  * -Winline
  * -Winvalid-pch
  * -Wstack-protector
* optimize options
  * -fstack-protector-all
  * -fmudflapth
* options étranges à garder sous le coude
  * -wrapper : Invoke all subcommands under a wrapper program.
  * -fvisibility-inlines-hidden (C++ dialect options)
  * http://gcc.gnu.org/onlinedocs/gcc/Template-Instantiation.html#Template-Instantiation
  * -include file : Process file as if #include "file" appeared as the first line of the primary source file.
  * -finput-charset=charset Set the input character set, used for translation from the character set of the input file to the source character set used by GCC.
  * -E -dM
  * -H
...

Résultat final :
```bash
à activer pour toutes les libs ?
-std=c++11
-fabi-version=6

-fmessage-length=0
```

Warnings :
* http://stackoverflow.com/questions/5283894/recommended-w-flags-for-building-c-with-gcc
* http://mces.blogspot.fr/2008/12/year-end-cleaning-ie-on-warning-options.html
```bash
-Wpedantic -Wall -Wextra -Weffc++
-Waggregate-return -Wconversion -Wctor-dtor-privacy -Wdouble-promotion -Wfloat-equal -Wformat=2 -Winit-self -Winline -Winvalid-pch -Wlogical-op -Wmissing-declarations -Wmissing-include-dirs -Wnoexcept -Wold-style-cast -Woverloaded-virtual -Wredundant-decls -Wshadow -Wstack-protector -Wstrict-null-sentinel -Wswitch-default -Wswitch-enum -Wuseless-cast -Wzero-as-null-pointer-constant
```
(attention à la version de gcc !)

-Wfatal-errors
```bash
   This option causes the compiler to abort compilation on the first error occurred rather than trying to keep going and printing further error messages.
```

Autres :
```bash
-fstack-protector-all -fmudflapth
```

## compilation
Notamment pour les dernières fonctions [[C++ 2011]].

Liens vers articles intéressantes :
* Officiel : http://gcc.gnu.org/wiki/InstallingGCC + http://gcc.gnu.org/wiki/FAQ#configure
* Compil depuis SVN, début d'instructions ici : http://gcc.gnu.org/svn.html
* exemple compil (windows mais informatif tout de même) : http://www.aristeia.com/Misc/gcc4ForWindows.html#buildinggcc
* ...

### Pré-requis (1)
On commence par installer des pré-requis :
```bash
sudo apt-get install flex
sudo apt-get install bison
sudo apt-get install g++-multilib (cf. http://www.cyberciti.biz/faq/x86_64-linux-error-gnustub-32h-missing-error-and-solution/ dans les commentaires)
```

### Téléchargement des sources

#### release officielle
Depuis http://gcc.gnu.org/mirrors.html puis
```bash
tar -jxvf <archive>.bz2
```

#### latest
Récupération depuis SVN : (cf. http://gcc.gnu.org/svn.html)
```bash
svn checkout svn://gcc.gnu.org/svn/gcc/trunk /srv/dev/tools/build/gcc_latest
cd /srv/dev/tools/build/gcc_latest
```
cf. même page, un script à lancer pour mettre à jour le checkout + le timestamp de certains fichiers spéciaux
```bash
./contrib/gcc_update
```
(inclut un [[svn]] update)

### Pré-requis (2)
Puis on suit les instructions officielles :
```bash
./contrib/download_prerequisites
```

### Configuration
gcc doit impérativement être configuré et compilé en [[out of source]] :
```bash
cd ..
mkdir gcc-build
cd gcc-build
```

Ensuite, il faut sélectionner des options de configuration. Celles-ci ne sont pas simple. Le mieux pour commencer est de regarder quelles options ont été utilisées pour le gcc par défaut de votre système et de les adapter :
```bash
echo "" | gcc -o /tmp/tmp.o -v -x c -
```
* L'explication (pas toujours claire) des options est ici : http://gcc.gnu.org/onlinedocs/libstdc++/manual/configure.html
* une expl. + détaillée de '-gnu-unique-object' et '-version-specific-runtime-libs' est dispo ici http://bulleforum.net/configuration-de-gcc-plus-de-details-sur-certaines-options-t4317.html

Mes valeurs pour compiler gcc 4.7 sous ubuntu 10.04 LTS x64 :
* **Version débug** :
```bash
../gcc_latest/configure --prefix=/srv/dev/tools/gcc47 --enable-languages=c,c++ --enable-libstdcxx-debug --enable-concept-checks --enable-libstdcxx-allocator=debug --enable-checking=release
```
* **version relase** :
```bash
TODO
```

gcc 4.8 RedHat 6.3 :
```bash
../gcc-4.8.0/configure --prefix=/home/`whoami`/bin --enable-bootstrap --enable-threads=posix --enable-__cxa_atexit --enable-languages=c,c++ --enable-version-specific-runtime-libs --enable-checking=release --with-cloog
```

Etudier les options de son gcc actuel :

Autres options possibles (à étudier) :
```bash
--with-gcc --disable-nls --without-x --enable-interpreter --enable-hash-synchronization
--enable-cxx-flags=FLAGS
--with-sysroot
--with-sysroot=dir
   Tells GCC to consider dir as the root of a tree that contains (a subset of) the root filesystem of the target operating system. Target system headers, libraries and run-time object files will be searched in there. More specifically, this acts as if --sysroot=dir was added to the default options of the built compiler. The specified directory is not copied into the install tree, unlike the options --with-headers and --with-libs that this option obsoletes. The default value, in case --with-sysroot is not given an argument, is ${gcc_tooldir}/sys-root. If the specified directory is a subdirectory of ${exec_prefix}, then it will be found relative to the GCC binaries if the installation tree is moved.

   This option affects the system root for the compiler used to build target libraries (which runs on the build system) and the compiler newly installed with make install; it does not affect the compiler which is used to build GCC itself.

   If you specify the --with-native-system-header-dir=dirname option then the compiler will search that directory within dirname for native system headers rather than the default /usr/include.
--with-build-sysroot
--with-build-sysroot=dir
   Tells GCC to consider dir as the system root (see --with-sysroot) while building target libraries, instead of the directory specified with --with-sysroot. This option is only useful when you are already u
```

Options **in**intéressantes :
* *--enable-version-specific-runtime-libs* : dans notre cas, on utilise un schéma d'arborescence qui contient déjà cette info
* ...
Puis
```bash
make -j 4
make install
```
et bingo :
```bash
----------------------------------------------------------------------
Libraries have been installed in:
   /srv/dev/tools/gcc20111226/libexec/gcc/x86_64-unknown-linux-gnu/4.7.0

If you ever happen to want to link against installed libraries
in a given directory, LIBDIR, you must either use libtool, and
specify the full pathname of the library, or use the `-LLIBDIR'
flag during linking and do at least one of the following:
   - add LIBDIR to the `LD_LIBRARY_PATH' environment variable
     during execution
   - add LIBDIR to the `LD_RUN_PATH' environment variable
     during linking
   - use the `-Wl,-rpath -Wl,LIBDIR' linker flag
   - have your system administrator add LIBDIR to `/etc/ld.so.conf'

See any operating system documentation about shared libraries for
more information, such as the ld(1) and ld.so(8) manual pages.
----------------------------------------------------------------------
```

### Validation
Comparer les options configure et les chemins de recherche de libs :
```bash
echo "" | gcc -o /tmp/tmp.o -v -x c -
echo "" | g++ -o /tmp/tmp.o -v -x c++ -
```
(à faire pour chaque version de gcc)

Autres commandes similaires :
```bash
gcc -print-search-dirs
gcc -print-sysroot
gcc -dumpmachine
gcc -dumpversion
gcc -dumpspecs
```

## Avancé

### versions multiples
http://stackoverflow.com/questions/8669732/how-to-properly-switch-between-gcc-versions

### couverture de code
[[gcov]]
* http://gcc.gnu.org/onlinedocs/gcc/Gcov-Intro.html#Gcov-Intro
* http://www.network-theory.co.uk/docs/gccintro/gccintro_81.html
* http://bobah.net/d4d/tools/code-coverage-with-gcov

### coloration
* soit [[colorgcc]]
* soit intégré (gcc 4.9) http://askubuntu.com/questions/282666/make-gcc-coloring-the-default

## Problèmes rencontrés

### Divers et variés
make et gcc ***ne fonctionnent pas*** à travers un partage samba ! Solution : Faire le partage de telle sorte que la compil se fasse sur le serveur !

### Utilisation de la mauvaise version de gcc / libstdc++
* http://stackoverflow.com/questions/4649079/g-and-libstdc
* Utiliser :
```bash
ldd (bin ou lib)
```

### /usr/bin/ld: cannot find -lgcc_s
Arrive après l'install d'une custom. cf. https://forums.fug-fr.org/cgi-bin/yabb2/YaBB.pl?num=1206914239 et http://www.mail-archive.com/debian-gcc@lists.debian.org/msg25676.html

Il semble que ceci suffit :

```bash
   ln -s libgcc_eh.a libgcc_s.a