* [[clang]]
* [[gold]]
* [[gcc]]
  * [[libstdc++]] http://gcc.gnu.org/onlinedocs/libstdc++/index.html
    * debug mode
  *
* [[valgrind]]
* libtool ? http://www.gnu.org/software/libtool/manual/libtool.html
* [[cmake]]
* [[X-LEGACY ccache]]
* [[audited objects]] : http://audited-objects.sourceforge.net/html/ao-synopsis.html
* Cling "an interactive C++ interpreter" https://root.cern.ch/cling

## Installation

### prérequis

### gcc
http://gcc.gnu.org/install/

### lib c++
http://gcc.gnu.org/onlinedocs/libstdc++/manual/configure.html
* --enable-concept-checks

## Utilisation

### std lib
Pour meilleure détection des fuites :
```c++

#include <cstdlib>

extern "C" void __libc_freeres(void);

void do_something() { }

  int main()
  {
    atexit(__libc_freeres);
    do_something();
    return 0;
  }
```

```c++
valgrind -v --num-callers=20 --leak-check=yes --leak-resolution=high --show-reachable=yes a.out
```

Data Race Hunting

...

With DRD, Helgrind and ThreadSanitizer you will need to define the macros like this:

```c++
 #define _GLIBCXX_SYNCHRONIZATION_HAPPENS_BEFORE(A) ANNOTATE_HAPPENS_BEFORE(A)
 #define _GLIBCXX_SYNCHRONIZATION_HAPPENS_AFTER(A)  ANNOTATE_HAPPENS_AFTER(A)
```


```c++

#include <exception> // for verbose termination handler, cf. http://gcc.gnu.org/onlinedocs/libstdc++/manual/debug.html

#include <cstdlib> // for atexit()

extern "C" void __libc_freeres(void); // special gcc libstdc++ function for having less false positive when using valgrind-like tools

int main()
{
   std::set_terminate(__gnu_cxx::__verbose_terminate_handler);
   atexit(__libc_freeres);

   ... (throw anything)

   return 0;
}
```

Safety mem catch : http://gcc.gnu.org/onlinedocs/libstdc++/manual/dynamic_memory.html


## À trier
* https://sites.google.com/a/chromium.org/dev/developers/testing/control-flow-integrity
* http://clang.llvm.org/docs/ControlFlowIntegrity.html
* https://github.com/google/sanitizers
