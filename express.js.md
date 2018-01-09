Voir aussi [[serveur]], [[base de données]], [[node.js]]...

## Introduction
* référence http://expressjs.com/4x/api.html
* fonctionnement interne : http://evanhahn.com/understanding-express-js/
* examples http://runnable.com/express
* futur / alternatives http://scotch.io/bar-talk/the-future-of-expressjs-and-alternatives

Migration depuis express 3 : intéressant car montre derniers changements
* https://github.com/strongloop/express/wiki/New-features-in-4.x
* with list of unbundled MW http://webapplog.com/migrating-express-js-3-x-to-4-x-middleware-route-and-other-changes/
* https://github.com/visionmedia/express/wiki/Migrating-from-3.x-to-4.x
* https://github.com/visionmedia/express/wiki/New-features-in-4.x


## Sécurité

### général
Voir aussi la page générale [[sécurité]]
* https://github.com/evilpacket/helmet
* http://scottksmith.com/blog/2014/09/04/simple-steps-to-secure-your-express-node-application/
CSP
* https://github.com/yahoo/express-csp
CSRF
* http://www.mircozeiss.com/using-csrf-with-express-and-angular/
* https://github.com/expressjs/csurf
SSL
* https://github.com/aredo/express-enforces-ssl
Signed cookies
* req.signedCookies
obfuscation
* x-powered by ?

### https
Voir aussi [[http]]
* https://www.npmjs.com/package/node-letsencrypt
* https://community.letsencrypt.org/t/node-js-configuration/5175

```

Cyril L [14:18]  
Please note that secure: true is a recommended option. However, it requires an https-enabled website, i.e., HTTPS is necessary for secure cookies. If secure is set, and you access your site over HTTP, the cookie will not be set. If you have your node.js behind a proxy and are using secure: true, you need to set "trust proxy" in express:

var app = express()
app.set('trust proxy', 1) // trust first proxy
app.use(session({
 secret: 'keyboard cat',
 resave: false,
 saveUninitialized: true,
 cookie: { secure: true }.   <- XXX secure = true requires HTTPS !
}))
```

### authentification
* si stockage local : utiliser bcrypt https://github.com/ncb000gt/node.bcrypt.js
  * https://crackstation.net/hashing-security.htm
  * http://codahale.com/how-to-safely-store-a-password/
* [[Passport]]
* https://github.com/bnoguchi/everyauth
* Stormpath
  * https://stormpath.com/blog/making-expressjs-authentication-fun-again/
  * https://stormpath.com/blog/choosing-nodejs-authentication-strategy/
* middlewares :
  * https://github.com/jaredhanson/connect-ensure-login

* http://guardianjs.com/
* http://dailyjs.com/2014/11/14/grant/
* https://hacks.mozilla.org/2014/10/passwordless-authentication-secure-simple-and-fast-to-deploy/
* https://stormpath.com/blog/token-auth-spa/
* AUTH https://github.com/sahat/satellizer
* https://github.com/rbudiharso/smsauth-example


## Utilisation

```bash
yarn add express
yarn add -D @types/express

yarn add express-session
yarn add -D @types/express-session

yarn add connect-redis
yarn add -D @types/connect-redis

yarn add connect-redis
yarn add -D @types/connect-redis
```


### Middlewares
* https://www.safaribooksonline.com/blog/2014/03/10/express-js-middleware-demystified/

```javascript
function post(req, res, next) {
    Promise.resolve().then(async function() {
        verifyParams(req)
        
        ...

        if (ok)
            return res.status(200).send({status: 'SENT'});

        const e = new Error('Failed to xyz');
        e.httpStatusHint = 500;
        log.error(e.message, {foo, bar});
        throw e;
    })
    .catch(next);
}
```


### configuration
The following settings are provided to alter how Express will behave:
```javascript
   env                    Environment mode, defaults to process.env.NODE_ENV (NODE_ENV environment variable) or "development"
   trust proxy            Enables reverse proxy support, disabled by default
   jsonp callback name    Changes the default callback name of ?callback
   json replacer          JSON replacer callback, null by default
   case sensitive routing Enable case sensitivity, disabled by default, treating "/Foo" and "/foo" as the same
   strict routing         Enable strict routing, by default "/foo" and "/foo/" are treated the same by the router
   view cache             Enables view template compilation caching, enabled in production by default
   view engine            The default engine extension to use when omitted
   views                  The view directory path, defaulting to "process.cwd() + '/views'"
   x-powered-by           Enables the X-Powered-By: Express HTTP header, enabled by default
```

```javascript
app.set(name, value)
app.enable(name)
app.disable(name)

app.get(name)
app.enabled(name)
app.disabled(name)
```

### Déclaration des routes
***ATTENTION use() vs get()***
* doc officielle http://expressjs.com/guide/routing.html
* https://www.safaribooksonline.com/blog/2014/03/13/parameterized-routes-express-js/
* tutoriel : http://kapoor.io/2015/04/express-4-routing-guide/

sub
```javascript
var express = require('express');
var app = module.exports = new express.Router();

app.get('/', ...);
app.get('/:id/locker', getLocker);
app.put('/:id/locker', bodyParser.json(), putLocker);
```
main
```javascript
var express = require('express');
var router = require(...);

var app = express();
app.use('/model', router); // <--- use()
```

### Service des requêtes
```javascript
app.use([path], function, function, function...)
```
Use the given middleware function, with optional mount path, defaulting to "/". The "mount" path is stripped and is not visible to the middleware function.

```javascript
res.status(404).sendfile('path/to/404.png');
```

```javascript
res.set('Content-Type', 'text/plain');
res.set('cache-control', 'private, max-age=0, no-cache');
res.set({
  'Content-Type': 'text/plain',
  'Content-Length': '123',
  'ETag': '12345'
})
```

```javascript
res.redirect('/foo/bar');
res.redirect('http://example.com');
res.redirect(301, 'http://example.com');
res.redirect('../login');
res.redirect('back');    <-- to referrer
```

```javascript
res.location('foo/bar');
res.location('http://example.com');
res.location('../login');
res.location('back');
```

```javascript
res.send(new Buffer('whoop'));
res.send({ some: 'json' });
res.send('some html');
res.send(404, 'Sorry, we cannot find that!');
res.send(500, { error: 'something blew up' });
res.send(200);
```

### Gestion des erreurs
* https://www.safaribooksonline.com/blog/2014/03/12/error-handling-express-js-applications/
* http://stackoverflow.com/questions/7151487/error-handling-principles-for-nodejs-express-apps
* XXX attenntion aux erreurs HTTP avant de toucher express https://extranet.atlassian.com/pages/viewpage.action?pageId=3664314741
```javascript
const express = require('express');
const app = express();
 
// all your middleware and routes here
 
const server = app.listen(8080, () => console.log('App listening on 8080'));
 
server.on('clientError', (error, socket) => {
  console.log(`Received invalid request. Error code ${error.code}`);
  socket.end('HTTP/1.1 400 Bad Request\r\nConnection: close\r\n\r\n');
});
```
#### signaler une erreur
http://stackoverflow.com/questions/7716691/how-to-properly-handle-errors-in-express
```javascript
(in a processing func, req, res)
User.get(id, function(err, user){
  if (err) return next(err);
  if (!user) return next(new Error('failed to find user'));
  req.user = user;
  next();
});
```

#### Gérer les cas d'erreurs
* erreur 404
* erreur de droits (sécurité)
* serveur en maintenance
* runtime error
* uncaught error

middlewares
* https://www.npmjs.org/package/express-err
* https://www.npmjs.org/package/express-error-handler


#### middleware de gestion d'erreur
"Any middleware that has a length of 4 (4 arguments) is considered error middleware."
* doc officielle http://expressjs.com/guide.html#error-handling
```javascript
const http = require('http');

app.use(function errorHandler(err, req, res, next) {
    if (!err) err = new Error('unknown error')
    log.error('app error handler: request failed!', err);
    const status = err.httpStatusHint || 500;
    res.status(status).send(`Something broke! Our devs are already on it! [${status}: ${http.STATUS_CODES[status]}]`);
});
```


## middlewares

* *"The order of which middleware are "defined" using app.use() is very important, they are invoked sequentially, thus this defines middleware precedence. For example, usually any logging middleware is the very first middleware you would use"*
* *"Though not mandatory error-handling middleware are typically defined very last, below any other app.use() calls"* http://expressjs.com/guide.html#error-handling
* favicon *"Typically this middleware will come very early in your stack (maybe even first) to avoid processing any other middleware if we already know the request is for /favicon.ico"*
  * hence try to "serve early" to avoid unneeded middlewares.

### servir des fichiers
* **sans middleware** : Use ExpressJS to Deliver HTML Files https://scotch.io/tutorials/use-expressjs-to-deliver-html-files
```javascript
res.sendFile()
```
* ecstatic

### à trier
```javascript
var app = express();

app.enable('trust proxy'); // for running behind nginx or equiv.

app.set('http_port', process.env.PORT || 7000);
app.set('views', path.resolve(__dirname, '/views'));
app.set('view engine', 'dust');


app.use(express.static(path.resolve(base, 'public')));
```
https://github.com/intesso/connect-livereload
```javascript
app.use(require('connect-livereload')({port: 35729}));
app.use('/assets', express.static(path.resolve(base, 'public/assets'), staticConfig));
app.use('/styleguide', express.static(path.resolve(base, 'public/styleguide'), staticConfig));
app.use(favicon(path.resolve(base, 'client/assets/img/favicon.ico')));
app.use(compress());
app.use(uuid());
app.use(expressLogger.request({log: logger.info.bind(logger)}));
app.use(require('./routes/ping'));
app.use(require('./routes/primus'));
app.use(auth());
app.use(require('./routes/client-logger'));
app.use(require('./routes'));
// 404 are handled immediately
app.use(errorHandler.httpError(404));
// other errors are logged
app.use(expressLogger.error({log: logger.error.bind(logger)}));
app.use(errorHandler({
```


## Templating

#### linkedin dustjs
Voir [[dustjs]]

## Test
Utiliser supertest https://github.com/visionmedia/supertest

```javascript
var express = require('express');
var request = require('supertest');
var proxyquire = require('proxyquire');

describe('Client routes', function () {

 beforeEach(function () {
   this.app = express();

   const clientRoutes = proxyquire(base + '/server/routes/client-routes', {
     '../middlewares/render-page': function () {
       return function (req, res) { res.send(200); };
     },
     '../services/acl': {
       isAllowed: function (userId, permissionName, cb) {
         cb(null, userId === 1);
       }
     },
     '../api/totest': {
       find: function (id, cb) {
         cb(null, [...][id]);
       }
     }
   });

   this.app.use(clientRoutes)
   this.app.use(function errorHandler(err, req, res, next) {
     if (!err) err = new Error('FOO')
     res.send(err.status || 500, err.message)
   })
 });

 describe('GET /articles/:id', function () {

   it('should allow users with article:accessAllArticles permission', function (done) {
     request(this.app)
       .get('/articles/1')
       .expect(200)
       .expect('Content-Type', /json/)
       .expect('Content-Length', '20')
       .end(done);
   });
```


## Avancé

### cache
Voir [[http]]

Express fait son malin. Il génère tout seul les etags (identifiants de ressources) et répond 304 si on génère la même ressource, pour économiser la bande passante. Mais le code est bien appelé !

```javascript
// fully disable cache for such requests
res.set('cache-control', 'public, max-age=0, no-cache');
```


## libs

### middlewares
* officiels express http://expressjs.com/api.html#middleware
* officiels connect http://www.senchalabs.org/connect/
* tiers connect https://github.com/senchalabs/connect/wiki
* gestion d'erreur https://github.com/neoziro/express-err

## Problèmes rencontrés

### Error: Can't set headers after they are sent.
deux appels à send ?

## à trier

* http://blog.mediumequalsmessage.com/understanding-expressjs-and-nodejs-as-a-medium-for-prototyping
* http://evanhahn.com/understanding-express-js/
* http://ericleads.com/2013/05/getting-started-with-node-and-express/
* express sub-apps http://www.therightcode.net/differences-between-express-3-and-express-4/
* http://scotch.io/tutorials/javascript/build-a-restful-api-using-node-and-express-4
* http://blog.tompawlak.org/new-features-node-express-4