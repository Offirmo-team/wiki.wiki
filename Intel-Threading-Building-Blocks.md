Site officiel : http://threadingbuildingblocks.org

# Introduction

Doc officielle :
* http://threadingbuildingblocks.org/docs/help/
* doxygen : http://threadingbuildingblocks.org/docs/doxygen/
* ...
Tutoriels :
* http://www.ibm.com/developerworks/aix/library/au-intelthreadbuilding/index.html
* http://binglongx.wordpress.com/2010/02/25/intel-threading-building-blocks-tbb-%E2%80%93-first-experience/
* ...
Références :
* http://software.intel.com/sites/products/documentation/doclib/tbb_sa/help/index.htm#reference/reference.htm
* ...
Autres intéressants :
* http://stackoverflow.com/questions/7130020/intel-tbb-vs-boost

# Installation
...

# Utilisation

## concurrent hash map
cf. http://software.intel.com/sites/products/documentation/doclib/tbb_sa/help/tbb_userguide/concurrent_hash_map.htm

```C++

#include "tbb/concurrent_hash_map.h"

// Structure that defines hashing and comparison operations for user's type.
// (taken directly from Intel example)
struct MyHashCompare
{
   static size_t hash( const std::string& x )
   {
       size_t h = 0;
       for( const char* s = x.c_str(); *s; ++s )
           h = (h*17)^*s;
       return h;
   }
   //! True if strings are equal
   static bool equal( const std::string& x, const std::string& y )
   {
       return x==y;
   }
};
// Our concurrent hash table
typedef tbb::concurrent_hash_map<std::string, SomeStuffPtr, MyHashCompare> EntryTable;

EntryTable table;
```

```C++
   // scope to remember to hold the accessor the least possible time
   {
       // read only
       EntryTable::const_accessor acc;
       if( impl_->table.find(acc, key) )
       {
           result = (*acc).second;
       }
   }
```

```C++
   // construct the pair we want to insert in the map
   EntryTable::value_type pair = std::make_pair(key, value);

   // scope to remember to hold the accessor the least possible time
   {
       // insert THEN keep a read only accessor
       EntryTable::const_accessor acc;
       impl_->table.insert(acc, pair);
       result = (*acc).second; // read it because it may be the given pair or another pair inserted just before us (race)
   }
```

# Divers
Liens intéressants :
```C++
 * ...
```

# Problèmes rencontrés

## ...
...