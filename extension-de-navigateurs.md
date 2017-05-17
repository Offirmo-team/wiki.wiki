Voir aussi [[navigateur]], [[Chrome]], [[Firefox]], [[javascript]], [[html]]...


## Introduction
Ajout de capacités. Non trivial. Se poser la question d'un [[bookmarklet]].


## Sécurité

### Content Security Policy
https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Content_Security_Policy#Default_Content_Security_Policy


## API s

### "WebExtensions" (Chrome, FF, Edge...)
WebExtensions : a cross-browser system for developing browser add-ons 

general doc
* Chrome https://developer.chrome.com/extensions
* Chrome http://stackoverflow.com/tags/google-chrome-extension/info
* FF https://developer.mozilla.org/en-US/Add-ons/WebExtensions
* FF https://github.com/mdn/webextensions-examples

APIs
* Manifest https://developer.chrome.com/extensions/manifest
* Chrome https://developer.chrome.com/extensions/api_index
* FF available APIs https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API
* FF compatibility table https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Browser_support_for_JavaScript_APIs

Tools
* https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Getting_started_with_web-ext


#### spécificités Chrome
https://developer.chrome.com/extensions/packaging

#### spécificités FF
```
about:addons
about:debugging#addons
```
* (deprecated) _~~XUL/XPCOM overlays, bootstrapped extensions and the Add-on SDK~~ will be deprecated_

#### spécificités Edge
* https://developer.microsoft.com/en-us/microsoft-edge/platform/documentation/extensions/
* https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Porting_a_Google_Chrome_extension
* available extensions https://developer.microsoft.com/en-us/microsoft-edge/extensions/

### Safari
https://developer.apple.com/library/content/documentation/Tools/Conceptual/SafariExtensionGuide/Introduction/Introduction.html



## Concepts
* background scripts
* content scripts https://developer.chrome.com/extensions/content_scripts
  * ++ injection https://www.formget.com/chrome-extension-inject-javascript/
* message passing
  * http://stackoverflow.com/questions/19197652/chrome-extension-to-send-message-from-popup-to-content-script
* ...



## Idées
* https://github.com/jim-thisplace/pewpew
* http://www.ismycomputeron.com/


## problèmes rencontrés

### ordre d'exécution des scripts injectés
* http://stackoverflow.com/questions/15730869/my-injected-script-runs-after-the-target-pages-javascript-despite-using-run
* http://stackoverflow.com/questions/13917047/how-to-get-a-content-script-to-load-after-a-pages-javascript-has-executed



## à trier
https://blog.mozilla.org/addons/2016/08/02/multi-process-firefox-and-add-ons-a-call-to-action/

many links in http://stackoverflow.com/questions/16056498/silent-install-of-chrome-extension-using-registry
* https://developer.chrome.com/webstore/inline_installation
* https://support.google.com/chrome/a/answer/188453?hl=fr
* http://blog.chromium.org/2012/12/no-more-silent-extension-installs.html
* https://wiki.mozilla.org/Add-ons/Extension_Signing
  * https://blog.mozilla.org/addons/2015/02/10/extension-signing-safer-experience/
  * https://wiki.mozilla.org/Addons/Extension_Signing
  * https://developer.mozilla.org/en-US/Add-ons/AMO/Policy/Reviews
  * https://blog.mozilla.org/addons/2015/04/15/the-case-for-extension-signing/

