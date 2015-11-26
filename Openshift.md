Voir aussi [[serveur]], [[node.js]]...

https://www.openshift.com

If you are using websocket, keep in mind that they don't work over 80 and 443 on openshift. They will get shifted to ports 8000 and 8443 respectively. 
https://www.openshift.com/content/websockets-on-port-80-and-443

## Problèmes rencontrés

### redirection vers https://.../app
* http://stackoverflow.com/questions/22538185/openshift-app-redirecting-to-https-domain-name-app
* https://forums.openshift.com/added-cname-alias-redirecting-to-httpsdomainapp
* https://forums.openshift.com/application-alias-redirect-problem
* https://forums.openshift.com/again-aliases-are-redirecting-and-app-get-404-error