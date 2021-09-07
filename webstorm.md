IDE pour [[appli web]], [[javascript]]. Voir aussi [[dev env]]

* Site officiel : http://www.jetbrains.com/webstorm/
* Blog http://blog.jetbrains.com/webstorm/

## Introduction
https://www.jetbrains.com/webstorm/documentation/WebStorm_ReferenceCard.pdf


## Installation

### Préparation

#### Ubuntu
http://confluence.jetbrains.com/display/IDEADEV/Inotify+Watches+Limit

```bash
sudo sysctl fs.inotify.max_user_watches=524288
```
http://askubuntu.com/questions/148171/dropbox-error-echo-100000-sudo-tee-proc-sys-fs-inotify-max-user-watches
```bash
sudo vim /etc/sysctl.conf
fs.inotify.max_user_watches=524288
```

bug ibus ? http://stackoverflow.com/questions/33651898/resolving-ibus-issue-ibus-prior-to-1-5-11-may-cause-input-problems


### install
via Jetbrain toolbox


### Réglages

#### 2021.2

Appearance & behavior
* Appearance
  * (linux) Override default fonts by : InputSansCompressed 11
  * side-by-side left and right?
  * Widescreen tool window layout
  * ?? Show memory indicator
* System settings
  * [ ] confirm before exiting
  * [ ] save files when switching...
  * [ ] back up files before saving

Keymap
* Mac OS X 10.5+
* (macOS) remove "editor actions > Delete line" with pomme + backspace
* (macOS) remove "go to definition" with altgr + space
* (macOS) change run commands à la "Chrome"
  * "Run > Resume program" de "alt + pomme + R" à F8
  * "Run > step over" de "alt + pomme + R" à F10
  * "Run > step into" de "alt + pomme + R" à F11

Editor
* General
  * [x] change font size on ctrl+wheel
  * [ ] move fragments with d&d
  * [x] ensure an empty line at the end of a file on Save
  * On save: remove trailing spaces on: *all lines*
  * Auto Import
    * [x] Unambiguous imports
  * Appearance
    * [x] Show whitespaces
  * Code Folding
    * [ ] collapse by default -> rien
  * Editor tabs
    * placement : left
    * [x] use small font
    * [x] mark modified tabs
    * ??? [ ] show tab tooltips
    * tab limit : 100
* Font
  * [change] Fira Code (retina) 12, line spacing 1.1
    * or Source Code Pro 13
* Color Scheme: Solarized light
  * General
    * Text > Whitespaces : 230/230/230 E6E6E6 OR D6D6D6 (solarized)
  * Debugger
    * Execution point background : 97BEFF
* Code style
  * unix separators
  * margin 120
  * [ ] wrap on typing.   NOO
  * default indent : tabs 3/3/0
  * JavaScript, TypeScript
    * smart tabs size 3, [x] indent *
    * Spaces: Within / ES6 Imports
    * Ponctuation: **Don't** use semicolon **always**, **single** quotes **always**, trailing comma **add when multiline**
    * 
* Inspections
  * Internationalisation
    * non ASCII characters weak warning only for identifiers
  * Javascript
    * Code style issues
      * [ ] Unterminated statement
      $ [ ] unneeded last commas (x2)
    * Naming conventions: disable all
* File encodings
  * tout UTF8
* Spelling
  * add custom dics

Plugins
```
## Downloaded
.env files support
.ignore
Awesome Console
BashSupport
CMD support
?? Color Ide  <- for interface to follow editor color
?? CommonJS AutoComplete
?? Css alphabetical Rearranger
Dilbert Daily Strip
??Docker Integration
??Dust
??ESLint
Grep Console  <-- + activer "ansi colors" http://stackoverflow.com/a/14584030/587407
Ini
??Inspection-JS
??Ionic Framework ?
Key promoter X
Lines sorter
Override File Language
??Require.js plugin
Show as...
??SnakeYAML ?
Solarized Themes
```

Version Control
* Show directories with changed descendants
* (add the repos)

Languages & Frameworks
* Javascript
  * ECMA 6
* Markdown: default layout Editor only

Réglages directement dans l'éditeur
* open new tabs at the end
* autoscroll from / to



#### W2017

Appearance & behavior
* Appearance
  * (linux) Override default fonts by : InputSansCompressed 11
  * Show memory indicator
  * Small labels in editor tabs
  * Widescreen tool window layout
* System settings
  * [ ] confirm application exit
  * [ ] save files on frame deactivation
  * [ ] use safe write

Keymap
* Mac OS X 10.5+
* (macOS) remove "editor actions > Delete line" with pomme + backspace
* (macOS) remove "go to definition" with altgr + space
* (macOS) change run commands à la "Chrome"
  * "Run > Resume program" de "alt + pomme + R" à F8
  * "Run > step over" de "alt + pomme + R" à F10
  * "Run > step into" de "alt + pomme + R" à F11

Editor
* General
  * [x] change font size on ctrl+wheel
  * [x] ensure line feed at end of line
  * [ ] enable d&d functionality in editor
  * Appearance
    * [x] Show whitespaces
  * Code Folding
    * [ ] collapse by default -> rien
  * Editor tabs
    * placement : left
    * [x] mark modified tabs
    * [ ] show tab tooltips
    * tab limit : 100
* Font
  * [change] Fira Code (retina) 12 / Source Code Pro 13
* Color Scheme
  * General
    * Text > Whitespaces : 230/230/230 E6E6E6 OR D6D6D6 (solarized)
  * Debugger
    * Execution point background : 97BEFF
* Code style
  * unix separators
  * margin 120
  * [ ] wrap on typing.   NOO
  * default indent : tabs 3/3/0
* Inspections
  * Javascript
    * Code style issues
      * [ ] Unterminated statement
      $ [ ] unneeded last commas (x2)
* File encodings
  * tout UTF8
* Spelling
  * add custom dics

Plugins
```
.ignore
Awesome Console
BashSupport
Bootstrap 4
CMD support
Color Ide  <- for interface to follow editor color
CommonJS AutoComplete
Css alphabetical Rearranger
Dilbert Daily Strip
Docker Integration
Dust
ESLint
Grep Console  <-- + activer "ansi colors" http://stackoverflow.com/a/14584030/587407
ini4Idea .ini
Inspection-JS
Ionic Framework ?
Key promoter X
Lines sorter
gfm or Markdown support (do NOT use JetBrains Markdown support, very slow !)
Override File Language
Require.js plugin
Show as...
SnakeYAML ?
```

old
```
AngularJS
Apache config .htaccess
Vagrant
```

Version Control
* Show directories with changed descendants
* (add the repos)

Languages & Frameworks
* Javascript
  * ECMA 6

Réglages directement dans l'éditeur
* open new tabs at the end
* autoscroll from / to


#### W11

Appearance & behavior
* Appearance
  * (linux) Override default fonts by : InputSansCompressed 11
  * Show memory indicator
  * Small labels in editor tabs
  * Widescreen tool window layout
* System settings
  * [ ] confirm application exit
  * [ ] save files on frame deactivation
  * [ ] use safe write

Editor
* General
  * [x] change font size on ctrl+wheel
  * [x] ensure line feed at end of line
  * [ ] enable d&d fonctionality in editor
  * Appearance
    * [x] Show whitespaces
  * Code Folding
    * [ ] collapse by default -> rien
  * Editor tabs
    * placement : left
    * [x] mark modified tabs
    * [ ] show tab tooltips
    * tab limit : 100
* Colors and Fonts
  * Font
    * [change] Source Code Pro 13
  * General
    * Text > Whitespaces : 230/230/230 E6E6E6
  * Debugger
    * Execution point background : 97BEFF
* Code style
  * unix separators
  * margin 120 [x] wrap on typing
  * default indent : tabs 3/3/0
* File encodings
  * tout UTF8
* Plugins
```
.ignore
MultiMarkdown ou gfm ?
BashSupport
Key promoter
Require.js plugin
Dust
Dilbert Daily Strip
Lines sorter
Vagrant
Show as...
grep console  <-- + activer "ansi colors" http://stackoverflow.com/a/14584030/587407
Ionic Framework ?
Apache config .htaccess
Awesome Console
Bootstrap 3 https://github.com/JasonMortonNZ/bootstrap3-phpstorm-plugin
CMD support
CommonJS AutoComplete
Css alphabetical Rearranger
Docker Integration
ESLint
ini4Idea .ini
Inspection-JS
Override File Language
```

Languages & Frameworks
* Javascript
  * ECMA 6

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
```
.ignore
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


## Problèmes rencontrés

### pas de refresh des tests unitaires karma
https://youtrack.jetbrains.com/issue/WEB-12496#comment=27-843303

### inotify
https://confluence.jetbrains.com/display/IDEADEV/Inotify+Watches+Limit

### ibus
https://youtrack.jetbrains.com/issue/IDEA-78860

### perfs
http://hamletdarcy.blogspot.fr/2008/02/10-tips-to-increase-intellij-idea.html

### AltGr + X = pas de `}`
