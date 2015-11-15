IDE pour [[appli web]], [[javascript]]

* Site officiel : http://www.jetbrains.com/webstorm/
* Blog http://blog.jetbrains.com/webstorm/

## Introduction

## Installation

### Préparation
http://confluence.jetbrains.com/display/IDEADEV/Inotify+Watches+Limit

```bash
sudo sysctl fs.inotify.max_user_watches=524288
```
http://askubuntu.com/questions/148171/dropbox-error-echo-100000-sudo-tee-proc-sys-fs-inotify-max-user-watches
```bash
sudo vim /etc/sysctl.conf
fs.inotify.max_user_watches=524288
```

### install
1. download
1. unpack
1. fix vmoptions
```bash
-Xms128m
-Xmx750m
-XX:MaxPermSize=350m
-XX:ReservedCodeCacheSize=96m
-Dawt.useSystemAAFontSettings=lcd
-Dswing.aatext=true
-Dsun.java2d.xrender=true
```

### Réglages
File -> Settings

#### W10
Appearance & behavior
* Appearance
  * Show memory indicator
  * Small labels in editor tabs
  * Widescreen tool window layout
* System settings
  * [ ] save files on frame deactivation
  * [ ] use safe write
Editor
* General
  * [x] ensure line feed at end of line
  * Appearance
    * Show line numbers
    * Show whitespaces
  * Editor tabs
    * placement : left
    * show dir for non unique
    * show tab tooltips -> non
    * tab limit : 100
  * Code Folding
    * [ ] collapse by default
* Colors and Fonts
  * Font
    * [change] Source Code Pro 13
  * General
    * Whitespaces : 230/230/230 E6E6E6
  * Debugger
    * Execution point background : 97BEFF
* Code style
  * unix separators
  * wrap
  * default indent : tabs
* File encodings
  * tout UTF8


#### W8


  * General

* *Javascript*
  * Libraries
    * node.js
  * Code Quality tools
    * *JSLint* -> NON
    * *JSHint* -> Utiliser fichier
* *Version Control*
  * -> *Confirmation*
    * "When files are created" ->  "do not add"
    *

### plugins
```bash
.gitignore support
markdown
BashSupport
Database Navigator
Key promoter
TabSwitch
CodeGlance
Require.js plugin
EditorConfig
Dust
Dilbert Daily Strip
Lines sorter
Vagrant
Frame switcher
Open in Github
Show as...
grep console  <-- + activer "ansi colors" http://stackoverflow.com/a/14584030/587407
```


## Projet

### Création
...

### Config

#### git
* projet
  * VCS -> "add unregistered git root"

#### env node
* project
  * Javascript
    * Libraries


## Utilisation

### navigation
http://hadihariri.com/2014/06/24/no-tabs-in-intellij-idea/