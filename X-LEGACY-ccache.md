Cache de compilation C/C++.

## Introduction
* site officiel : http://ccache.samba.org/
* man : http://ccache.samba.org/manual.html
* ...

## Installation
```bash
tar xzfv ccache-3.1.7.tar.gz
cd ...
export MAKE=make
./configure --prefix=/data/infinity/ccache-3.1.7
make
make install
```

cache à 10Go
```bash
ccache -M 10G
```

test :
```bash
ccache -C -z
ccache -s
touch common/gen/genDebug.h
```

## à trier

```bash

### ccache (experimental)
export CCACHE_UMASK=002
export CCACHE_DIR=/xyz/ccache/cache
export CCACHE_NODIRECT=1

#export CCACHE_PREFIX=icpc

#export CCACHE_CPP2=1

#export CCACHE_PREPROCESS_OVERRIDE=/usr/bin/gcc

#CCACHE_EXTRAFILES

#CCACHE_DISABLE

#CCACHE_CC

#export CCACHE_LOGFILE=/xyz/ccache/log.txt

# you can set CCACHE_SLOPPINESS to time_macros

#CCACHE_RECACHE