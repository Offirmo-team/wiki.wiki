Voir aussi [[réseaux sociaux]]


## Introduction


## tokens
Rappel : toutes les interactions avec l'API facebook se font dans le contexte d'une "app" facebook.
* doc officielle https://developers.facebook.com/docs/facebook-login/access-tokens
* Bonnes explications https://www.sammyk.me/access-token-handling-best-practices-in-facebook-php-sdk-v4 http://www.devils-heaven.com/facebook-access-tokens/
* les tokens ont des permissions ("scopes")
* Outils :
  * Access Token Tool https://developers.facebook.com/tools/accesstoken/
    * donne des *short-lived user tokens* et permet aussi leur extension
  * Access Token Debugger https://developers.facebook.com/tools/debug/accesstoken


Procédure :
1. créer une app
  * on obtient un "app token" et un "app secret"
  * on peut construire (mais dangereux) un "app access token" avec app_id|app_secret
  * on peut aussi obtenir un "app access token" hashé avec GET oauth/access_token

### Obtention d'un token de publication à durée illimitée
Pour publier sur une page en tant qu'app, il faut un token particulier. Méthode pour l'obtenir :

1. se logger sur facebook
1. être admin de la page où l'on veut publier
1. être développeur facebook (il suffit d'accéder à https://developers.facebook.com/)
1. être admin d'une appli (en créer une quelconque si besoin, pas besoin qu'elle soit publique)
1. aller sur l'appli facebook "Graph API Explorer" https://developers.facebook.com/tools/explorer/
1. sélectionner une appli dont on est admin et cliquer sur "get token -> get access token"
1. dans la popup qui s'ouvre, cliquer sur "extended permissions" et choisir : manage_pages, publish_actions et publish_pages (d'après la doc on n'a pas besoin de publish_actions mais en pratique ça ne marche que si on l'a) puis faire "Get access token"
1. rapidement (moins d'une heure) cliquer sur "debug" à côté du token, ce qui ouvre cette fenêtre :
1. cliquer sur "Extend Access Token" (c'est pour avoir ce bouton qu'il faut utiliser une appli dont on est admin), on obtient ça :
1. copier ce "long-lived token" et retourner dans l'onglet "Graph API Exploer" précédent. Y coller le token dans l'input "Access Token". Dans le champ "GET", écrire "me/accounts" et faire "submit". On obtient qq chose comme ça :
1. le résultat est la liste des pages dont on est admin. Trouver celle sur laquelle on veut publier et copier son "access token" (et son page id si on ne l'a pas déjà). Tester cet access token dans le débugger de token, on doit avoir ça :

Fini. On a créé un token à durée illimitée (Expires : Never) avec les droits de publication (Scopes : manage_pages, publish_pages, publish_actions, public_profile) sur la page voulue (Profile ID) qui publiera en tant que l'app utilisée (App ID)

On peut utiliser ce token pour publier sur la page en utilisant l'API facebook node (https://github.com/Thuzi/facebook-node-sdk/) :

```javascript
var FB = require('fb');
FB.setAccessToken('le_fameux_token_quon_a_eu_tant_de_mal_à_générer');
FB.api('/' + page_id + '/feed', 'post', { message: 'Hello from node.js !'}, function (res) {
	if(!res || res.error) {
		console.error(!res ? 'error occurred' : res.error);
		return;
	}
	console.log('Post Id: ' + res.id);
	console.log(res);
});
```


## SDK
Tous (officiels et tiers) https://developers.facebook.com/docs/apis-and-sdks

### javascript
https://developers.facebook.com/docs/javascript

### node.js
semi-officiel https://github.com/Thuzi/facebook-node-sdk/ (annonce http://www.thuzi.com/blog/2013/04/23/thuzi-added-as-a-facebook-technology-partner/)