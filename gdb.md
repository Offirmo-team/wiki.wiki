Site officiel : http://www.gnu.org/software/gdb/

## Introduction

## remote gdb
cross compiling gdb :
* installer cygwin
* installer libs : gcc (paquet *gcc4*), make, bison, flex, ncurses (*libncurses-devel*), expat (*libexpat1-devel*)
* télécharger les sources
* décompresser
* dans le dossier des sources :
```bash
./configure --with-expat --target=x86_64-linux-gnu
```
(redhat n'est pas reconnu mais le reste l'est)
```bash
make
make install
```
le résultat est dans usr/local/bin/x86_64-redhat-linux-gnu-gdb.exe

Lancement en remote : http://davis.lbl.gov/Manuals/GDB/gdb_17.html
Sur la machine cible :
```bash
gdbserver host:2345 a.out
```
Sur la machine windows :
```bash
x86_64-linux-gnu-gdb.exe a.out
target remote dev3:2345
```

## Problèmes rencontrés