Voir aussi [[Adobe PhoneGap]], [[développement mobile]], [[Android]], [[iOs]]...

* Which to Use: Cordova or PhoneGap? http://www.informit.com/articles/article.aspx?p=2478076

## Introduction
https://cordova.apache.org/
* doc officielle https://cordova.apache.org/docs/en/latest/ + https://cordova.apache.org/docs/en/latest/guide/next/index.html
* Introduction to Apache Cordova http://www.informit.com/articles/article.aspx?p=2235541
* Anatomy of a Cordova Application http://www.informit.com/articles/article.aspx?p=2338355

* ++ http://www.agingcoder.com/programming/2015/02/21/lessons-learned-from-5-years-of-phonegapcordova-development/
* https://www.addthis.com/blog/2014/10/27/7-things-to-consider-when-making-ios-and-android-apps-with-cordova-or-phonegap/

Concepts
* events
* hooks
* plugins https://cordova.apache.org/docs/en/latest/guide/support/index.html#core-plugin-apis
* upgrades https://cordova.apache.org/docs/en/latest/guide/next/index.html#handling-upgrades
* debugging https://cordova.apache.org/docs/en/latest/guide/next/index.html#debugging-cordova-apps
* config.xml https://cordova.apache.org/docs/en/latest/config_ref/index.html


## Installation
* [[Node.js]]
* Pour appli Windows : Visual Studio https://www.visualstudio.com/downloads/download-visual-studio-vs
* Pour appli Android : [[Android#Installation]]


## Utilisation
```bash
npm install -g cordova
cordova create <path> com.myCompany.myApp Title
cd <path>

cordova platform add browser
cordova platform add android
cordova platform add ios
cordova platform add electron
cordova requirements

npm i -g ios-deploy
gem install cocoapods

sudo apt-get install click cmake libicu-dev pkg-config devscripts qtbase5-dev qtchooser qtdeclarative5-dev qtfeedback5-dev qtlocation5-dev qtmultimedia5-dev qtpim5-dev libqt5sensors5-dev qtsystems5-dev
cordova platform add ubuntu
```
`cordova run browser`

### iOs
remote debug needs Safari tech preview
* https://stackoverflow.com/questions/50972680/missing-web-inspector-settings-in-simulator
* https://www.wikihow.com/Enable-Developer-Mode-on-an-iPhone

Attention aux règles App Store https://techcrunch.com/2020/06/18/interview-apples-schiller-says-position-on-hey-app-is-unchanged-and-no-rules-changes-are-imminent/

## plugins
* +++ curated list of verified plugins http://plugins.telerik.com/cordova


## Avancé
* Modifying manifests http://docs.phonegap.com/phonegap-build/configuring/config-file-element/
* Android permissions

### [[AngularJS]]
```
bower install ngCordova
jspm install bower:ngCordova
```


## tosort
* http://docs.phonegap.com/en/2.7.0/index.html
  * http://tech.pro/tutorial/1336/phonegap-and-angularjs-the-start
