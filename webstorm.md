IDE pour [[appli web]], [[javascript]]. Voir aussi [[dev env]], [[warp terminal]]

## Introduction
* Site officiel : http://www.jetbrains.com/webstorm/
* Blog http://blog.jetbrains.com/webstorm/

## Installation

via Jetbrains toolbox via brew

### Réglages (2026.1)

Directly in UI
* top bar: (right click) change project color 543D46
* top left
  * show: bookmarks, GitHub copilot
  * Behavior
    * open files/dir with single click
    * always select
    * ?? autoscroll from / to
  * Appearance -> File Nesting
    *  `.ts` -> `.cjs; .cjs.map; .d.ts; .d.ts.map; .js; .js.map; .mjs; .mjs.map; .stories.ts; .stories.tsx; .tests.ts; .test.ts`
    *  `.tsx` -> `.d.ts; .d.ts.map; .js; .js.map; .jsx; .jsx.map; .stories.tsx`
* Bottom bar:
  * [x] "memory indicator"
  * Help -> change memory settings
* in editor:
  * disable "refactor" thingy
  * disable the "?" thingy


Appearance & behavior
* Appearance
  * Theme: Islands light
    * editor color: Solarized? (Tyler Thraikill ?)
  * Accessibility
    * Use custom font: Fira Sans Condensed 14 or InputSansCompressed 11
  * UI Options
    * [x] Compact mode
    * [x] always show full path
    * [ ] D&D with alt only
    * [x] Use project color
  * Tree Views
    * [x] show indent guides
    * [x] Use smaller indents
  * Tool Windows
    * [x] side-by-side left + right
    * [x] Widescreen tool window layout
* System settings
  * Open project in:  new window
  * [ ] confirm before exiting
  * [ ] save files when switching...
  * [ ] back up files before saving
* File Colors
  * [ ] enable file colors = too bright + unneeded
* Notifications
  * "Dependencies from package.json = no notif, no tool


Keymap
* MacOs (copy)
* remove all conflicting shortcuts (listed at the bottom) then close & re-open
* Main Menu > Navigate:
  * back & forward: clear then assign extra mouse buttons
* Bépo
  * (macOS) remove "pomme + backspace" 
  * (macOS) remove "altgr + space" = `_`
  * (macOS) remove "altgr + X" = `}`
  * (macOS) remove "altgr + K" = `~`
* (macOS) change run commands à la "Chrome"
  * "Run > Resume program" de "alt + pomme + R" à F8
  * "Run > step over" de "alt + pomme + R" à F10
  * "Run > step into" de "alt + pomme + R" à F11

Editor
* General
  * [ ] change font size on ctrl+wheel
  * [ ] move code fragments with d&d
  * Rich-Text Copy
    * [ ] copy as rich text (can't see any use)
  * On Save
    * [x] remove trailing spaces on: *all lines*
      * [ ] keep trailing on caret line
    * [x] remove trailing blank lines
    * [x] ensure end with a line break
  * Auto Import
    * [ ] Unambiguous imports on the fly <-- NOO or greedily re-import on paste!
  * Appearance
    * [x] highlight occurence of selected text (or TODO different color?) 2024/11 doesn't work well
    * [x] Show whitespaces
    * [ ] show intention bulb
  * Code Folding
    * [ ] collapse by default -> rien
  * Editor tabs
    * placement : left
    * [x] mark modified tabs
    * tab limit : 100
  * Smart Keys
    * Javascript
      * [x] start template $
* Code editing
  * [x] highlight: usage of element at caret ???
* Font
  * [x] enable ligatures
  * Optional change
    * Fira Code (retina) 12, line spacing 1.1
    * or Source Code Pro 13
* Color Scheme: Solarized light
  * General
    * Editor > Tabs > Selected tab *bold* + `EEE8D5` (solarized bg)
    * Text > Whitespaces : 230/230/230 E6E6E6 OR D6D6D6 (solarized)
  * Debugger
    * Execution point background : 97BEFF
* Code style
  * unix separators
  * margin 120
  * [ ] wrap on typing.   NOO
  * default indent : tabs 3/3/3
  * JavaScript **+ TypeScript (set from: JS)**
    * Tabs and indents
      * smart tabs size 3, [x] indent *
    * Spaces
      * Within
        * ES6 Imports
    * Wrapping and Braces
      * space around braces
    * Ponctuation
      * **Don't use** semicolon **always**
      * Use **double** quotes **always**
      * trailing comma **add when multiline**
    * Imports
      * use file extension: always
      * [ ] use directory imports (not with new native modules + node type stripping)
* Inspections
  * Internationalisation
    * non ASCII characters weak warning only for identifiers
  * Javascript
    * Code style issues
      * [ ] Unterminated statement
    * Naming conventions: disable all
* File encodings
  * tout UTF8
* Live Templates: add in "JavaScript": applicable "everywhere", [x] reformat to style
  * [ ] assert, ius
  * `clog` -> ``console.log(`XXX $END$`)``
  * `cerr` -> ``console.error(`XXX $END$`)``
  * `nimp` -> ``throw new Error(`Not implemented!`)``
  * `xlog` -> ``console.xlog(`$END$`)``
  * `xerr` -> ``console.xerror(`$END$`)``
* Natural Languages
  * Spelling
    * add custom dics

Plugins
```
## Installed > /downloaded
.env files
.gitattributes support
.ignore
Claude Code
GitHub Copilot
Gruvbox - Theme
Indent Rainbow
JetBrains AI Assistant
Lines sorter
Mise
Oxc
ProjectTree Color Highlighter PATCHED
Rainbow Brackets (Lite - Free)

~lastedited~
~Browserlist~
~Debug to cursor~
~Extra ToolWindow Colorful Icons~
~Favourite Directory~
~Rainbow CSV~
~TreeInfotip~
Show as... (for debugger)
Awesome Console -> clickable links in console
Solarized Themes 4lex4
```

Version Control
* Confirmation
  * Do not add
* git
  * Automatically exclude ignored from analysis


Directories
* excluded folders node_modules;.turbo;.wrangler;~~tosort


Languages & Frameworks
* Javascript
  * ECMA 6
* Markdown: default layout Editor only

Tool
* oxfmt on save


Advanced Settings:
* Editor
  * [x] Don't copy/cut empty lines
* Editor Tabs
  * perform X with double-click on editor tab


## Problèmes rencontrés

### keyboard
* brackets: ’’
  * réglage macos keyboard
  * disposition bépo apostrophe typographique :((((
* can’t type &
  * raccourci spécial pendant search & replace
* AltGr + X = pas de `}`

### pas de refresh des tests unitaires karma
https://youtrack.jetbrains.com/issue/WEB-12496#comment=27-843303

### inotify
https://confluence.jetbrains.com/display/IDEADEV/Inotify+Watches+Limit

### ibus
https://youtrack.jetbrains.com/issue/IDEA-78860

### perfs
http://hamletdarcy.blogspot.fr/2008/02/10-tips-to-increase-intellij-idea.html


## TOSORT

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
