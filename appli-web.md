Voir aussi [[développement mobile]], [[javascript]], [[serveur]], [[API web]], [[css]], [[html]], [[yeoman]], [[webstorm]], [[bower]], [[bootstrap]], [[node.js]], [[AngularJS]], [[require.js]], [[express]], [[mocha]], [[chai]], [[backbone]], [[jquery]], [[module web]]...

http://www.motherfuckingwebsite.com/ & http://bettermotherfuckingwebsite.com/

## Introduction
single page webapp.

Docs générales
* technos http://www.webplatform.org/
* front end best practices http://isobar-idev.github.io/code-standards/
* e-book "Programming JavaScript Applications" http://chimera.labs.oreilly.com/books/1234000000262/index.html
* APIs https://developer.microsoft.com/en-us/microsoft-edge/platform/status/

### Techniques
https://docs.google.com/document/d/1DMacL7iwjSMPP0ytZfugpU4v0PWUK0BT6lhyaVEmlBQ/edit#
* Offline & Realtime Synchronization
* Offline Access Policies
* Realtime Multi-User Presence
* Session-Persisted App State
* Offline Support with Proactive Caching
* Offline Archiving and Querying
* High Frequency, Multi-Client Data Synchronization
* Multi-Client Shared State & Predictive Cache
* Multiplayer board game
* Multiplayer RPG


## [[Sécurité]]
Voir aussi [[sécurité]] et [[javascript#sécurité]].

### introduction
* https://www.owasp.org
  * TOP 10 dangers https://www.owasp.org/index.php/Top_10_2013-Top_10
  * reset mots de passe http://security.stackexchange.com/questions/105124/why-should-you-redirect-user-to-login-page-after-password-reset
* CSRF http://yehg.net/lab/pr0js/articles/A_Most-Neglected_Fact_About_CSRF.pdf?1386252751
* exercice avec exemples concrets : http://www.slideshare.net/starbuck3000/trouvez-la-faille-confoo-2012
* http://www.slideshare.net/snipeyhead/dotscale-2014
* attaque https://blog.cloudflare.com/an-introduction-to-javascript-based-ddos/

### Généralité
* https://stormpath.com/blog/secure-single-page-app-problem/
* http://wiki.dreamhost.com/Troubleshooting_Hacked_Sites
* http://www.sitepoint.com/strengthen-user-authentication-and-preserve-user-experience
* http://blog.meadhbh.org/2013/08/in-defense-of-javascript-cryptography.html
* Emily Stark at Hack Reactor - JavaScript and Web Security http://www.youtube.com/watch?v=6_3pomxyp8M
* bonne explication Same origin policy http://security.stackexchange.com/questions/67889/why-do-browsers-enforce-the-same-origin-security-policy-on-iframes

#### check list
tous les classiques :
* SSL / TLS / HTTPS : voir [[http#ssltls]]
* SQL, OS, LDAP injections
* broken auth and security
* XSS and clickjacking
* direct object references leaks
* security misconfiguration
* sensitive data exposure
* missing access control (least privilege !)
* CRSF
* 3rd party modules
* unvalidated redirects

plus quelques uns plus rarement mentionnés :
* mettre un délai systématique sur le test de mot de passe (brute force)
* ne pas charger toute l'appli tant que pas logué (contre le DOS)
* redemander le mot de passe sur action sensible, et maintenir cet état qq instants
  * fait par GitHub = sudo mode
  * utiliser APIs log, absence pour sortir de ce mode en avance
* si un mot de passe est en cours de saisie, l'effacer immédiatement si la page est passée en arrière plan ou dans tous les cas au bout de X secondes
  * ex. un utilisateur qui tape son mot de passe puis s'absente avant d'avoir validé
  * m'est arrivé, Fortunéo le fait

### authentification
* https://passwordless.net/
* https://medium.com/@ninjudd/passwords-are-obsolete-9ed56d483eb
* faire son propre serveur OAuth2 https://github.com/jaredhanson/oauth2orize
* +++ hashage https://blogs.dropbox.com/tech/2016/09/how-dropbox-securely-stores-your-passwords/

### Techniques
http://security.stackexchange.com/questions/58215/are-random-urls-a-safe-way-to-protect-profile-photos

### Technos
* http://en.wikipedia.org/wiki/Strict_Transport_Security
* https://devcenter.heroku.com/articles/websocket-security
* https://devcenter.heroku.com/articles/ssl-endpoint
* http://blog.opal.io/crypto-in-the-browser.html

### Libs
* https://keybase.io/triplesec/
* https://github.com/evilpacket/helmet
* https://github.com/yahoo/xss-filters
* sanitize https://code.google.com/p/google-caja/
  * https://github.com/chriso/node-validator + plugins

### Outils
* http://www.peter-eigenschink.at/projects/steganographyjs/showcase/
* https://cloud.google.com/tools/security-scanner/


## Conception
Conseils google :
* https://developers.google.com/web/fundamentals/
* https://developers.google.com/webmasters/mobile-sites/?hl=fr

UX
* http://uxdesign.cc/

Autres
* http://sixrevisions.com/project-management/website-architecture/
* http://www.sitepoint.com/5-free-wireframe-applications/
* https://developer.apple.com/library/ios/#documentation/UserExperience/Conceptual/MobileHIG/Introduction/Introduction.html
* http://nobackend.org/

Principes de conception
* mobile first  http://www.pompage.net/traduction/mobile-d-abord
* API first  http://blog.isotoma.com/2014/02/api-first/
* offline first  http://offlinefirst.org/
* +++ bonnes pratiques http://goodui.org/ (http://improve.goodui.org/)

## Reuse : frameworks, modules

### frameworks
"one new framework every day"
http://codeofrob.com/entries/a-comparison-of-various-js-frameworks-using-cold-hard-data.html

côté serveur : voir [[node.js]]

* [[angular.js]]
* [[react]]

* http://cordova.apache.org/
* http://docs.phonegap.com/en/2.7.0/index.html
  * http://tech.pro/tutorial/1336/phonegap-and-angularjs-the-start

* http://montagejs.org/
  * http://montagejs.org/docs/kitchen-sink/#dynamicText
  * http://montagejs.github.io/mfiddle/#
  * http://renaun.com/blog/2013/05/my-first-montagejs-application/
  * http://keyholesoftware.com/2012/08/06/montage/

### Modules

#### Utilisation de modules
* AMD https://github.com/amdjs/amdjs-api/wiki/AMD
* http://killdream.github.io/2013/06/06/node-modules-to-rule-them-all.html
* http://www.netmagazine.com/features/essential-javascript-top-five-script-loaders
* http://blog.startifact.com/posts/overwhelmed-by-javascript-dependencies.html
* http://flippinawesome.org/2013/07/01/building-a-javascript-library-with-grunt-js/
* https://github.com/gfranko/amdclean
* "the module pattern" http://alistapart.com/article/the-design-of-code-organizing-javascript

#### Dépôts de modules
* **bower http://sindresorhus.com/bower-components/**
* microlibs http://microjs.com/
* https://github.com/component/component/wiki/Components

#### Gestionnaire de modules
Intro : http://tech.pro/tutorial/1190/package-managers-an-introductory-guide-for-the-uninitiated-front-end-developer
* [[bower]] repo http://sindresorhus.com/bower-components/
* http://jamjs.org/
* http://browserify.org/
* http://www.jsdb.io/?sort=trending
* ...

#### Chargeur de ressources
* [[require.js]]
* https://github.com/amdjs/amdjs-api/wiki/Loader-Plugins
polyfills, chargement conditionnel...
* http://stackoverflow.com/questions/11763458/how-to-optimally-serve-and-load-javascript-files
* http://stackoverflow.com/questions/5257923/how-to-load-local-script-files-as-fallback-in-cases-where-cdn-are-blocked-unavai/5522383#5522383
* http://raptorjs.org/ (eBay)
* [[yepnope.js]] a l'air simple et offre un excellent chargement conditionel. Il est inclus optionellement dans [[modernizr]] donc autant utiliser les 2 d'un coup

### Composants de framework

#### Modèle
* [[backbone]]
  * http://dhruvaray.github.io/backbone-associations/specify-associations.html

#### templates

Choix
* http://stackoverflow.com/questions/7788611/what-javascript-template-engines-you-recommend
* ++++ http://garann.github.io/template-chooser/

[[dustjs]] par linkedin

## outils

### IDE
* [[webstorm]] http://www.jetbrains.com/
* brackets

### En ligne
Combo :
* banque d'icônes SVG http://thenounproject.com/
* générateur de fonte d'icônes http://icomoon.io/app/#

### test / debug
* [[webdriver]]
* TU + replay https://github.com/facebook/huxley
* https://github.com/substack/testling
* harness https://github.com/scriby/browser-harness
* http://nightwatchjs.org/
* https://github.com/defunctzombie/zuul

Remote debug
* https://developer.chrome.com/devtools/docs/remote-debugging
* http://moduscreate.com/enable-remote-web-inspector-in-ios-6/

Inspection
* platform detection https://github.com/bestiejs/platform.js
* https://github.com/andrewbredow/Library-Detector-for-Chrome

### dev divers

* puer ! http://developer.telerik.com/featured/3-useful-tools-local-development-testing/
```bash
npm install -g puer
puer
```
* node simple server https://www.npmjs.org/package/serve
```bash
serve
```
* python SimpleHTTPServer
```bash
python -m SimpleHTTPServer 8080
```

### autres
* [[yeoman]] http://yeoman.io/index.html
* [[grunt]] http://gruntjs.com/ http://frederic-hemberger.de/artikel/grunt-buildtool-for-frontend-projects  http://gruntjs.com/getting-started
* ...

## gestion d'utilisateurs
* https://en.wikipedia.org/wiki/Social_login
* http://portablecontacts.net/


## UX

### design
http://learndesignprinciples.com/index.html

* ++ the laws of emotion in design http://blog.fluidui.com/the-laws-of-emotion-in-design/
* https://econsultancy.com/blog/64096-18-pivotal-web-design-trends-for-2014
* http://blog.teamtreehouse.com/web-design-trends-found-in-startup-homepages
* First Time User Experiences http://firsttimeux.tumblr.com/about
* Outdated http://sideproject.io/outdated-ux-patterns/
* ui qui marche http://www.codinghorror.com/blog/2014/02/complaint-driven-development.html
* à ne PAS faire http://theoatmeal.com/comics/websites_stop
* vitesse http://www.webperformancetoday.com/2014/07/16/eight-tricks-improve-perceived-web-performance/
* https://medium.com/philosophie-is-thinking/the-when-why-and-how-of-designing-in-browser-3c7fa2ebcb94
* ...

* http://darkhorseanalytics.com/blog/data-looks-better-naked/
* http://darkhorseanalytics.com/blog/clear-off-the-table/

3 règles http://www.fastcodesign.com/3041374/3-rules-of-app-design-according-to-yahoos-marissa-mayer
* The Two Tap Rule
* The 5-Point Rule
* The 98% Rule

#### icônes
* pas top "The best icon is a text label" http://thomasbyttebier.be/blog/the-best-icon-is-a-text-label

#### responsive
http://blog.froont.com/9-basic-principles-of-responsive-web-design/

#### polices
Voir aussi [[css#Typographie]]
* "Web Design is 95% Typography" https://ia.net/know-how/the-web-is-all-about-typography-period
* +++ les meilleures http://thomasbyttebier.be/blog/the-best-ui-typeface-goes-unnoticed
* support http://www.cssfontstack.com/

Classiques
* Lucida Grande (large)  http://lucidafonts.com/fonts/family/lucida-grande
* Verdana (Microsoft, bien lisible, ex. pour mots de passes) http://www.microsoft.com/typography/fonts/family.aspx?FID=1
* <strike>Helvetica</strike> serrée et peu lisible
non-standard mais bien lisibles et vastes en support UTF-8 :
* Roboto (Google) http://www.google.com/design/spec/style/typography.html
* Noto, police Google avec bon support [[i18n]] http://www.google.com/get/noto/
* Ubuntu http://font.ubuntu.com/
* Fira Sans (Firefox) https://www.mozilla.org/en-US/styleguide/products/firefox-os/typeface/
Autres
* comic sans http://www.comicsanscriminal.com/ comic neue http://comicneue.com/

* http://www.w3schools.com/cssref/css_websafe_fonts.asp
* http://practicaltypography.com
  1. http://practicaltypography.com/typography-in-ten-minutes.html
  1. http://practicaltypography.com/summary-of-key-rules.html
  * http://practicaltypography.com/system-fonts.html
  * http://practicaltypography.com/helvetica-and-arial-alternatives.html

### Architecture de page
* Bon exemple http://engineering.flipboard.com/2014/03/web-layouts/
* parallaxe https://medium.com/@dhg/82ced812e61c

#### outils
* [[inkscape]]
* https://projectparfait.adobe.com/

### themes

#### couleurs
* +++ http://www.colorhunt.co/
* ++ https://github.com/rekire/MaterialColorGenerator
* http://colourco.de/
* http://www.colourlovers.com/
* http://colorbrewer2.org/
* http://www.alsacreations.com/tuto/lire/1619-creer-facilement-une-palette-de-couleurs-accessibles.html

## Rendu visuel

### Templates
voir [[dustjs]], [[FormatJS]]

### stylage
Voir aussi [[css]]
* http://lesscss.org/
* http://davidwalsh.name/add-rules-stylesheets

### Typographie
Voir [[css#Typographie]] pour la technique.

Règles :
* http://typographisme.net/post/Les-espaces-typographiques-et-le-web
* Typographie sur le web http://edu.ca.edu/typo/

*L’apostrophe est probablement le signe typographique le plus malmené de nos jours :
```bash
taper directement au clavier : ’
dans le code HTML inscrire : <nowiki>&#8217;</nowiki>
dans le code HTML inscrire : <nowiki>&rsquo;</nowiki>
```
*

### responsive
* explication des types d'adaptation http://liquidapsive.com/
* tailles d'écran par popularité http://screensiz.es/phone
* http://www.sitepoint.com/series/understanding-responsive-web-design/
  * http://www.sitepoint.com/build-a-responsive-mobile-friendly-website-from-scratch-dive-into-the-code/
* outils
  * http://www.sitepoint.com/viewport-resizer-bookmarklet/
  * http://www.opera.com/it/developer/mobile-emulator
  * http://crossbrowsertesting.com/
* http://www.sitepoint.com/responsive-web-design-too-fragile/
* http://www.sitepoint.com/build-a-responsive-mobile-friendly-website-from-scratch-responsive-rules/
* http://www.sitepoint.com/7-responsive-web-design-tips/
* http://stackoverflow.com/questions/8456455/mobile-web-how-to-get-physical-pixel-size
* ...

### snippets
* norme http://oembed.com/
* sass (pour des url ou pour partager son propre site) http://embed.ly/

### Texte enrichi
Totalement non trivial si on veut UTF8, entités, etc.

* http://commonmark.org/
  * http://blog.codinghorror.com/standard-markdown-is-now-common-markdown/

## SEO / indexation
* OK maintenant ? http://googlewebmastercentral.blogspot.fr/2014/05/understanding-web-pages-better.html
* https://developers.google.com/webmasters/ajax-crawling/
* http://www.webdesignerdepot.com/2013/05/seo-sanity-check-part-1-googles-penguin-and-panda-updates/
* Open graph http://ogp.me/
* bloquer google bot "Using meta tags to block access to your site" https://support.google.com/webmasters/answer/93710?hl=en
* ...

## Historique / bouton retour
* http://www.webdesignerdepot.com/2013/03/how-to-manage-the-back-button-with-javascript/
* https://github.com/browserstate/history.js
* ...


## persistence

### DB
Voir [[base de données]]

### session storage
* http://www.sitepoint.com/a-better-cookie-html5-and-web-storage/

### Local storage
* http://www.w3.org/TR/webstorage/
* http://www.w3.org/TR/IndexedDB/
* https://hacks.mozilla.org/2014/02/localforage-offline-storage-improved/ https://github.com/mozilla/localForage

### migrations
https://github.com/gabesoft/trans


## offline usage
offline detection ?
* websocket ?
application cache
* http://alistapart.com/article/application-cache-is-a-douchebag
* spec http://www.w3.org/TR/2011/WD-html5-20110525/offline.html
* https://github.com/gr2m/appcache-nanny
* bookmarklet d'aide http://westciv.com/tools/manifestR/
* solution complète et complexe http://labs.ft.com/2012/08/basic-offline-html5-web-app/

## emails
Voir [[courriel]].
* http://www.kidozen.com/building-graphical-email-reports-using-casperjs/


## download / upload
* http://www.webdesignerdepot.com/2013/04/how-to-use-the-download-attribute/


## performances
* http://www.24joursdeweb.fr/2014/le-web-mobile-et-la-performance/
* http://aerotwist.com/blog/my-performance-audit-workflow/

### Outils
https://www.dareboost.com/fr/home

### Chargement
* http://stevesouders.com/hpws/rules.php
* http://www.slideshare.net/bluesmoon/frontend-performance-beginner-to-expert-to-crazy-person

### multi-coeur
* core count http://blog.wg.oftn.org/post/51125082905/core-estimator

Threads
* http://easywebworker.com/
* https://zapier.com/engineering/intro-to-web-workers/
* http://communistjs.com/
* http://meteorhacks.com/fibers-eventloop-and-meteor.html

### Optimisation
* https://hacks.mozilla.org/2013/05/optimizing-your-javascript-game-for-firefox-os/
* srcset
  * http://www.w3.org/html/wg/drafts/srcset/w3c-srcset/
  * http://eightmedia.github.io/yass.js/
* cache manuelle : http://addyosmani.github.io/basket.js/
* cache https://github.com/topcloud/cachemere

### Cache
* Cache du navigateur : Voir [[http]]

### CDN
...


## libs

### gros blocs
* https://github.com/punkave/apostrophe
* ghost getghost

### [meta] repos de libs
* http://www.unheap.com/
* http://jster.net/
* http://darsa.in/
* pas mal http://www.thepetedesign.com/
* http://sindresorhus.com/bower-components/

### test / debug / inspection
* http://www.jsdb.io/view/conditioner

### fullscreen
* http://www.webdesignerdepot.com/2013/03/how-to-use-the-fullscreen-api/
* lib : https://github.com/sindresorhus/screenfull.js

### page
* http://wicky.nillia.ms/headroom.js/
* http://www.thepetedesign.com/demos/purejs_onepage_scroll_demo.html

### animation
* http://sparkbox.github.io/bouncy-ball/
* http://easings.net/fr
* http://dan-silver.github.io/ElementTransitions.js/

### favicon
* http://lipka.github.io/piecon/
* http://tommoor.github.io/tinycon/
* http://lab.ejci.net/favico.js/

### graphisme
* https://github.com/kangax/fabric.js
* https://github.com/maxogden/voxel-engine
* http://paperjs.org/about/
SVG
* http://svgjs.com/
* http://snapsvg.io/
Vidéo
* http://vagnervjs.github.io/frame-player/

### polyfills
* pour bootstrap IE6-8 https://github.com/scottjehl/Respond
* various, AMD https://github.com/cujojs/poly
* https://github.com/jondavidjohn/hidpi-canvas-polyfill

### progression / état
* https://github.com/HubSpot/pace
* http://github.hubspot.com/offline/docs/welcome/
* http://nanobar.micronube.com/
* CSS spinners http://projects.lukehaas.me/css-loaders/

### Temps
* https://github.com/icholy/Duration.js

### Stockage
* https://github.com/tantaman/LargeLocalStorage

### emojy
http://www.emoji-cheat-sheet.com/
* http://www.producthunt.com/danlev/collections/emoji-products
* http://hassankhan.github.io/emojify.js/
* https://github.com/mwunsch/rumoji

### widgets

#### Pour framework bootstrap
* http://ruby.bvision.com/blog/please-stop-embedding-bootstrap-classes-in-your-html
* http://bootstraphero.com/the-big-badass-list-of-twitter-bootstrap-resources

#### Formatage multi-langue
* http://momentjs.com/
* http://numeraljs.com/

#### Formulaires
* https://github.com/elclanrs/jq-idealforms
* http://togakangaroo.github.io/persistState/
* http://firstopinion.github.io/formatter.js/demos.html
* http://athaeryn.github.io/flyLabel.js/
* http://creditcardjs.com/
*
##### Validation des données
* https://github.com/folktale/data.validation
* https://github.com/josdejong/ducktype

##### Champs de formulaires
* sélecteurs
  * http://brianreavis.github.io/selectize.js/
  * http://ivaynberg.github.io/select2/
  * http://groenroos.github.io/minimalect/
  * http://igor10k.github.io/ikSelect/
  * https://github.com/harvesthq/chosen
* Édition
  * in place http://vitalets.github.io/x-editable/
  * Texte massif http://www.theguardian.com/info/developer-blog/2014/mar/20/inside-the-guardians-cms-meet-scribe-an-extensible-rich-text-editor
    * https://github.com/guardian/scribe
    * https://github.com/quilljs/quill/
    * http://ckeditor.com/
  * code
    * https://github.com/jakiestfu/Behave.js
  * JSON
    * http://stackoverflow.com/questions/998832/gui-based-or-web-based-json-editor-that-works-like-property-explorer
    * http://jsoneditoronline.org/ https://github.com/josdejong/jsoneditor
    * http://json.bubblemix.net/#
* dates
  * http://www.eyecon.ro/bootstrap-datepicker/ http://eternicode.github.io/bootstrap-datepicker/
  * https://github.com/ChiperSoft/Kalendae

#### loader
* http://labs.voronianski.com/ngActivityIndicator.js/
#### popup (général)
* http://github.hubspot.com/vex/docs/welcome/
* http://dimsemenov.com/plugins/magnific-popup/
#### carousel
* http://kenwheeler.github.io/slick/
#### breadcrumb
* https://github.com/ncuillery/angular-breadcrumb
* http://jquery-plugins.net/xbreadcrumbs-jquery-plugin
* http://jquery-plugins.net/jbreadcrumb-collapsible-breadcrumb-navigation-with-jquery
#### scrollbars
* http://baijs.nl/tinyscrollbar/
* http://jscrollpane.kelvinluck.com/
* http://demos.flesler.com/jquery/scrollTo/
* http://manos.malihu.gr/jquery-custom-content-scroller/
#### préférences
* http://workshop.chromeexperiments.com/examples/gui/#1--Basic-Usage
#### compte à rebours
* http://www.tripwiremagazine.com/2013/04/jquery-countdown-scripts.html
* http://keith-wood.name/countdown.html
#### aide
* http://heelhook.github.io/chardin.js/
* http://easelinc.github.io/tourist/
* http://pagenotes.com/pagenotes/tooltipTemplates.htm
* http://usablica.github.io/intro.js/
* hopscotch
#### Diagrammes
* graphiques et diagrammes http://www.highcharts.com/
#### Upload
* http://fineuploader.com/index.html
* https://github.com/Wildhoney/ngDroplet

#### temps / date / heure
* http://trevoro.net/2013/whats-your-timezone/
* https://github.com/mseeley/timer
* https://github.com/bfattori/timersjs
* http://arshaw.com/fullcalendar/
* http://flipclockjs.com/
#### Tables
* responsive https://github.com/filamentgroup/tablesaw
* datatables + plugins
  * http://www.designyourway.net/blog/resources/28-useful-plugins-to-enhance-your-tables-efficiency/
  * http://datatables.net/forums/discussion/8789/tips-for-using-datatables-with-very-large-data-sets/p1
  * http://datatables.net/extras/scroller/
  * http://www.lab4games.net/zz85/blog/2012/06/23/virtual-rendering-1000000-items-efficiently/
* http://handsontable.com/index.html
#### spécifiques
* carte bancaire https://github.com/jessepollak/card
* calendrier kylestetz.github.io/CLNDR/
* carte de France https://github.com/neveldo/jQuery-Mapael
* https://github.com/facebook/puewue-frontend
* http://kdzwinel.github.io/JS-OCR-demo/
* http://tlindig.github.io/position-calculator/
* jeux de couleurs https://github.com/davidmerfield/randomColor
* knob https://github.com/aterrien/jQuery-Knob
#### Tuiles
* http://isotope.metafizzy.co/index.html
#### graphes
* http://cytoscape.github.io/cytoscape.js/
#### à trier
* http://getwordsmith.co/
* http://caroufredsel.dev7studios.com/index.php
* http://jpanelmenu.com
* http://leafletjs.com/index.html
* https://github.com/mbostock/d3
* https://github.com/hakimel/reveal.js
* uri http://medialize.github.io/URI.js/
* http://blog.stevensanderson.com/2012/08/01/rich-javascript-applications-the-seven-frameworks-throne-of-js-2012/
* http://stackoverflow.com/questions/1191865/code-for-a-simple-javascript-countdown-timer
* https://github.com/mintchaos/flippant.js
* http://flipclockjs.com/
* http://aehlke.github.io/tag-it/
* https://github.com/2fdevs/videogular

## Accessibilité
* http://blog.paciellogroup.com/2013/02/using-wai-aria-landmarks-2013/


## Communication

### ajax
...

### Websockets
* http://socket.io/#how-to-use
* tysoncadenhead.com/blog/getting-started-with-socket-io

### autres
* [[WebRTC]]
  * http://www.webrtc.org/
  * http://www.html5rocks.com/en/tutorials/webrtc/basics/
* base64/32 https://github.com/mattrobenolt/node_nibbler
* https://github.com/videlalvaro/gifsockets


## contrôle

### clavier
* http://www.webdesignerdepot.com/2012/10/restricting-input-with-jquery/
* ...

### touch
* ...

### copier/coller
*Les navigateurs hormis IE empêchent en JS pur de copier dans le clipboard (pour des raisons de sécurité). Les workarounds possible : utiliser Flash... ou simplifier la vie à l'utilisateur en sélectionnant pour lui (de façon visible ou masquée).*

* http://stackoverflow.com/questions/400212/how-to-copy-to-the-clipboard-in-javascript
* http://stackoverflow.com/questions/17527870/how-does-trello-access-the-users-clipboard


## i18n

### Références
* http://www.loc.gov/standards/iso639-2/php/code_list.php
* http://en.wikipedia.org/wiki/ISO_3166-1
* base https://mledoze.github.io/countries/

### bases
* https://developers.facebook.com/docs/opengraph/guides/internationalization?locale=fr_FR

### détection de la langue
* browser prefs
* cookie explicite
* lieu
* facebook :
  * header
  * option
* négociation
  * https://github.com/jed/locale

### lib
* Mozilla moderne http://l20n.org/
* classique bien featurée, compatible dust [[FormatJS]]
* https://www.npmjs.com/package/messageformat
  * outil lié http://l10ns.org/
* gettext modernisé ? http://slexaxton.github.io/Jed/
* airbnb http://airbnb.github.io/polyglot.js/
* https://hacks.mozilla.org/2013/04/localize-your-node-js-service-part-1-of-3-a-node-js-holiday-season-part-9/
* http://ejohn.org/blog/a-strategy-for-i18n-and-node/
* ...

### widget de choix
* ...

### à trier
* http://stackoverflow.com/questions/11345812/web-application-internationalization-do-it-server-side-or-client-side
* https://github.com/SlexAxton/messageformat.js
* http://www.mindmagma.com/jquery/lingua/demo.htm
* https://github.com/martinandert/counterpart
* ...


## jeu

Inventaire
* http://packery.metafizzy.co/draggable.html

Graphisme
* CutJS http://dailyjs.com/2014/04/10/cutjs/ http://cutjs.org/
* https://famo.us/

Son
* http://keithwhor.com/music/
* http://01org.github.io/jWebAudio/
* http://flippinawesome.org/2013/10/28/audio-synthesis-in-javascript/
* http://blog.jetienne.com/blog/2014/02/18/webaudiox-a-dry-library-for-webaudio-api/

frameworks
* http://weblog.bocoup.com/building-multiplayer-html5-games-with-cloak/
* https://playcanvas.com/
* https://www.scirra.com/construct2
* http://impactjs.com/


### à trier
* http://js13kgames.com/
* http://phaser.io/
* http://creativejs.com/2013/06/physically-based-rendering-physics-simulation/
* pathfinding : https://github.com/prettymuchbryce/easystarjs
* http://www.sitepoint.com/the-wds-title-sequence-explained-html5-and-css3-in-action/
* http://www.sitepoint.com/html5-video-cross-browser-fall-backs
* http://sitepointcom.createsend1.com/t/y-l-trkkhtk-xhjdtydht-bl/
* http://coquette.maryrosecook.com/
* téléphone comme contrôleur : http://www.muzzley.com/
* http://jster.net/blog/mienfield-author-interview#.UVwg3Fcto78
* http://microjs.com/#games
* http://www.impressivewebs.com/demo-files/question-mark-js/
* https://github.com/EvanBurchard/tyranoscript

## Qualité / test
* http://www.sitepoint.com/adobe-shuts-browserlab/
* http://www.sitepoint.com/modern-ie-browser-testing/


## Problèmes rencontrés

### Compatibilité navigateurs
* http://status.modern.ie/
* http://www.chromestatus.com/features


## Divers

### gestion onglets
#### cycle de vie

visible invisible ?

fermeture ? avertissement ?

https://github.com/ai/visibilityjs

#### communication inter onglets
http://ponyfoo.com/articles/cross-tab-communication

### Liens docs base
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype#Methods
* [[semver]] http://semver.org/
* [[bower]] components http://sindresorhus.com/bower-components/
* [[require.js]]  http://requirejs.org/docs/api.html
* [[AngularJS]]  http://angularjs.org/
* [[bootstrap]] http://getbootstrap.com/components/

## à trier
* https://github.com/KapIT/observe-shim/
* http://www.sitepoint.com/a-drag-and-drop-planning-board-with-html5/

AMP
* https://github.com/ampproject/amphtml/blob/master/DESIGN_PRINCIPLES.md

libs
* https://github.com/danielstjules/pattern-emitter/
* https://github.com/artnez/urltree
* https://github.com/sentientwaffle/llquantize
* https://github.com/ahultgren/hamster