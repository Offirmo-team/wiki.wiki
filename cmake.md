"cross platform [[make]]". Voir aussi [[scons]].

## Introduction

Site officiel : http://www.cmake.org/

Références :
* http://www.cmake.org/cmake/help/cmake2.6docs.html
  * commandes : http://www.cmake.org/cmake/help/cmake2.6docs.html#section_Commands
  * options : http://www.cmake.org/cmake/help/cmake2.6docs.html#section_Options
* http://cmake.org/Wiki/CMake_Useful_Variables

Bonne doc :
* http://www.cmake.org/Wiki/CMake
* http://www.cmake.org/Wiki/CMake_FAQ
* http://www.vtk.org/Wiki/CMake/Examples
* developpez.com : http://florian-goujeon.developpez.com/cours/cmake/initiation/
* http://redmine.emweb.be/projects/wt/wiki/Using_CMake

## Installation
```bash
sudo apt-get install cmake
sudo apt-get install cmake-curses-gui
```

## Utilisation (compilation)
-- prefix ? options ? debug mode ?

## Utilisation (écriture)

### syntaxe de base
* en-tête (obligatoire) :
```bash
cmake_minimum_required(VERSION 2.6)
```
* commentaires :
```bash

# ceci est un commentaire
```
* débug
```bash
message("\n\thello world")
message(${toto})
```
* env var
```bash
$ENV{name}
(...) this is how you can access environment variables from cmake files.
It returns the content of the environment variable with the given name (e.g. $ENV{PROGRAMFILES})
```

### conditions
```bash
 if(variable)   True if the variable's value is not empty, 0, N, NO, OFF, FALSE, NOTFOUND, or <variable>-NOTFOUND.
 if(NOT variable)
 if(variable1 AND variable2)
 if(variable1 OR variable2)
 if(COMMAND command-name)   True if the given name is a command, macro or function that can be invoked.
 if(POLICY policy-id)    True if the given name is an existing policy (of the form CMP<NNNN>).
 if(TARGET target-name)  True if the given name is an existing target, built or imported.
 if(EXISTS file-name)
 if(EXISTS directory-name)
 if(file1 IS_NEWER_THAN file2)
 if(IS_DIRECTORY directory-name)
 if(IS_ABSOLUTE path)
 if(variable MATCHES regex)
 if(string MATCHES regex)
 if(variable LESS number)
 if(string LESS number)
 if(variable GREATER number)
 if(string GREATER number)
 if(variable EQUAL number)
 if(string EQUAL number)
 if(variable STRLESS string)
 if(string STRLESS string)
 if(variable STRGREATER string)
 if(string STRGREATER string)
 if(variable STREQUAL string)
 if(string STREQUAL string)
 if(version1 VERSION_LESS version2)
 if(version1 VERSION_EQUAL version2)
 if(version1 VERSION_GREATER version2)
 if(DEFINED variable)
```

### variables utiles
```bash
${PROJECT_NAME}
${CMAKE_BUILD_TYPE}
${CMAKE_MODULE_PATH}
${CMAKE_SOURCE_DIR}
${CMAKE_CXX_FLAGS}

```

### Choisir le mode de compil par défaut
http://www.cmake.org/Wiki/CMake_FAQ#How_can_I_change_the_default_build_mode_and_see_it_reflected_in_the_GUI.3F
```bash

# set the default build mode if none set
IF(NOT CMAKE_BUILD_TYPE)
   SET(CMAKE_BUILD_TYPE Debug CACHE STRING
       "Choose the type of build, options are: None Debug Release RelWithDebInfo MinSizeRel."
       FORCE)
ENDIF(NOT CMAKE_BUILD_TYPE)
message("* Current build type is : ${CMAKE_BUILD_TYPE}")
```

### Ajouter ou modifier des modes de compil
http://stackoverflow.com/questions/11437692/how-to-add-a-custom-build-type-to-cmake-targetting-make

### Ajouter des cibles
```bash
ADD_CUSTOM_TARGET
```

Utilisation de COMMAND
```bash
SET( TEST test_params.sh hello world toto | grep hello )
COMMAND ${TEST} (+ VERBATIM)
```
OK
```bash
SET( TEST "test_params.sh hello world toto | grep hello" )
COMMAND ${TEST} (+ VERBATIM)
```
NOK
```bash
SET( TEST "test_params.sh" "hello" "world" "toto" "|" "grep" "hello" )
COMMAND ${TEST} (+ VERBATIM)
```
OK
```bash
SET( COVERAGE_PRE_EXEC_CMD_IF_NEEDED find . -name '*.gcda' | xargs rm 2>/dev/null )
COMMAND ${TEST} (+ VERBATIM)
```
NOK

Voir aussi : commande *separate_arguments*

http://majewsky.wordpress.com/2010/08/14/tip-of-the-day-cmake-and-doxygen/

## Avancé

### changer de compilateur
[[clang]] ou [[gcc]] : http://stackoverflow.com/questions/7031126/switching-between-gcc-and-clang-llvm-using-cmake

## Problèmes rencontrés
Une première solution est de relancer cmake avec des options de débug :
```bash
cmake --trace --debug-output
```

## à trier
* http://stackoverflow.com/questions/7879630/using-c0x-in-xcode-4-2-project-via-cmake
* http://stackoverflow.com/questions/3134660/how-to-apply-different-compiler-options-for-different-compilers-in-cmake