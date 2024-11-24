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
via Jetbrain toolbox via brew


### Réglages

#### 2024.3

Bottom bar:
* "show memory indicator"
* Help -> change memory settings

Appearance & behavior
* Appearance
  * Theme: Light with light header
  * Accessibility
    * Use custom font: Fira Sans Condensed 14 (linux) InputSansCompressed 11
  * UI Options
    * [x] Compact mode
    * [ ] D&D with alt only
    * [x] Use project color
  * Tree Views
    * [x] show indent guides
    * [x] Use smaller indents
  * Tool Windows
    * [x] side-by-side left and right?
    * [x] Widescreen tool window layout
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
  * [ ] change font size on ctrl+wheel
  * [ ] move fragments with d&d
  * On Save
    * [x] remove trailing spaces on: *all lines*
      * [ ] keep trailing on caret line
    * [x] remove trailing blank lines
    * [x] ensure end with a line break
  * Auto Import
    * [x] Unambiguous imports
  * Appearance
    * [x] highlight occurence of selected text (or TODO different color?)
    * [x] Show whitespaces
  * Code Folding
    * [ ] collapse by default -> rien
  * Editor tabs
    * placement : left
    * ~~[x] use small font~~
    * [x] mark modified tabs
    * tab limit : 100
* Font
  * [x] enable ligatures
  * Optional change
    * Fira Code (retina) 12, line spacing 1.1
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

### keyboard
* brackets: ’’
  * réglage macos keyboard
  * disposition bépo apostrophe typographique :((((
* can’t type &
  * raccourci spécial pendant search & replace
* AltGr + X = pas de `}`
