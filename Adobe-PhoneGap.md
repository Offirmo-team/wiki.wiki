La version commerciale d'Adobe (et aussi ancien nom) Voir aussi [[Apache Cordova]], [[développement mobile]], [[Android]], [[iOs]]...

* Which to Use: Cordova or PhoneGap? http://www.informit.com/articles/article.aspx?p=2478076

Adobe PhoneGap étant basé sur Cordova, sur cette page se trouvent seulement les infos propres à PhoneGap. La partie commune est sur [[Apache Cordova]].

## Introduction
* http://phonegap.com/
* PhoneGap Build https://build.phonegap.com/
  * http://docs.phonegap.com/phonegap-build/overview/


## Installation

### App
* http://phonegap.com/getstarted/

### CLI
* http://docs.phonegap.com/references/phonegap-cli/

```bash
nvm use 6
npm install -g phonegap
```

## Utilisation

### Création d'une App
```bash
phonegap create [options] <path> [id [name [config]]]
--name, -n <name>         application name (default: "Hello World")
--id, -i <package>        package name (default: "com.phonegap.hello-world")
--template <name>         create app using an existing app template
--copy-from, -src <path>  create project using a copy of the www folder from an existing project
--link-to <path>          symlink/shortcut to the www folder of another project without copying
```

```bash
phonegap create phonegap-hello-world --id "net.offirmo.hello_world"
phonegap cordova platform add --save browser
phonegap cordova platform add --save android
phonegap cordova platform add --save ios
phonegap platform save
phonegap plugin remove cordova-plugin-camera cordova-plugin-contacts cordova-plugin-geolocation cordova-plugin-network-information cordova-plugin-media-capture cordova-plugin-vibration cordova-plugin-file-transfer cordova-plugin-file cordova-plugin-dialogs cordova-plugin-media
phonegap plugin save
```


### PhoneGap build
https://build.phonegap.com/apps

```bash
phonegap remote login
phonegap remote build android
```
