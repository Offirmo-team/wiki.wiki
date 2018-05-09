See also [[google]]

## Introduction
Google developers https://developers.google.com/

* all products https://developers.google.com/products/
* all products in a list https://developers.google.com/apis-explorer/#p/
* Curated list
  * people https://developers.google.com/people/
  * [[google analytics]] https://developers.google.com/analytics/devguides/collection/analyticsjs/ + https://developers.google.com/analytics/devguides/collection/gtagjs/
  * e-mail markup https://developers.google.com/gmail/markup/
  * captcha https://developers.google.com/recaptcha/
  * ...

Concepts
* API Discovery Document https://developers.google.com/api-client-library/javascript/features/discovery
* scope
* OAuth2 https://developers.google.com/api-client-library/javascript/features/authentication

## Utilisation
Client lib https://developers.google.com/api-client-library/

### Général
Structure:
1. google account
1. project / app
  * must be verified: https://support.google.com/cloud/answer/7454865
1. Auth infos:
  * API key
  * client id
  * scope
  * either just the API key is needed, either all 3: https://developers.google.com/api-client-library/javascript/features/authentication

### JavaScript

#### browser
Using the "google API Client Library" https://developers.google.com/api-client-library/javascript/start/start-js
* Complete reference https://developers.google.com/api-client-library/javascript/reference/referencedocs
* sample given by Google: https://github.com/google/google-api-javascript-client/blob/master/samples/authSample.html
* Demos:
  * http://www.offirmo.net/web-tech-experiments/browser/vanilla/saas_010_google_apis_sample.html
  * http://www.offirmo.net/web-tech-experiments/browser/vanilla/saas_004_google_people.html
  * http://www.offirmo.net/web-tech-experiments/browser/vanilla/saas_004_google_people.html

#### node
https://github.com/google/google-api-nodejs-client


## Problèmes rencontrés

### Error: The request does not have valid authentication credentials.

### Uncaught TypeError: Cannot read property 'error' of undefined
