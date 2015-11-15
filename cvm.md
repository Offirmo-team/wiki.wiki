[[C]]/[[Cplusplus]] Version Manager

inspiré de [[Ruby Version Manager|rvm]] https://rvm.io// + bundler http://gembundler.com/gemfile.html .

gère des "composants".

```bash
c++vm
c++vm help
c++vm status
c++vm list
c++vm new gcc47default
c++vm new system
```

## spec
```bash
c++vm new test
c++vm use test
c++vm status
c++vm set_compfile
c++vm update
c++vm delete test
```

## dev

### 3
```bash
setup_git.sh
git status
```

```bash
cd /srv/dev/misc/offirmo-shell-lib
./misc/fix_exec_flag.sh
cd /srv/dev/misc/offirmo-shell-lib/spec
```

```bash
cd /srv/dev/misc/cvm
./misc/fix_exec_flag.sh

cd /srv/dev/misc/cvm-enabled_test_proj
rm -rf /srv/dev/misc/cvm_data
```

```bash
c++vm
c++vm new test2
c++vm set_compfile
c++vm update
c++vm upgrade
```

```bash
setup_git.sh
cd /srv/dev/wt/nomrpg
```

### nomrpg

```bash
export BOOST_ROOT=/home/ubuntu/.cvm/compsets/nomrpg1/result/lib.boost.1.51
export BOOST_INCLUDEDIR=$BOOST_ROOT/include
export BOOST_LIBRARYDIR=$BOOST_ROOT/lib
```

```bash
zlibc zlib1g zlib1g-dev python-dev
sudo apt-get install libbz2-dev
```

```bash
cvm_exec cmake -Wdev ../wt-xp
ccmake .
cvm_exec make
```

```bash
export CMAKE_LIBRARY_PATH=$LD_LIBRARY_PATH
export CMAKE_INCLUDE_PATH=/home/ubuntu/.cvm/compsets/nomrpg1/result/lib.wt.20120915
```

### 4
```bash
cd /srv/dev/home/bin/offirmo-shell-lib/spec
```

```bash
cvm mark_managed_rsrc_ok "/infinity_tmpfs/ut1kab/cvm_data/cache/shared/src" "lib.wt.3.2.3.src"
```

```bash
cd /srv/dev/misc/c++vm-test
c++vm set_compfile
c++vm update
```

### 5
```bash
cd /Home/ut1kab/bin/offirmo-shell-lib/spec
cd ~/xp/c++vm-test