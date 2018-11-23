Voir aussi [[serveur]], [[navigateur]]...

## Introduction
...

## Sécurité

### Attaques
http://blog.safebreach.com/2016/02/09/http-response-splitting-in-node-js-root-cause-analysis/

### SSL/TLS
* bonne intro https://confs.imirhil.fr/20141116_ubuntu_chiffrofete/tls.html
* cas réel https://developer.washingtonpost.com/pb/blog/post/2015/12/10/moving-the-washington-post-to-https/

Outils
* https://www.howsmyssl.com/
* security headers http://cyh.herokuapp.com/cyh

Obtenir un certificat :
* gratuit https://letsencrypt.org/
* gratuit https://aws.amazon.com/certificate-manager/
* https://sslmate.com/  (cf. https://konklone.com/post/switch-to-https-now-for-free)


## Version
* 2
* 3 https://daniel.haxx.se/blog/2018/11/11/http-3/


## Concepts / références

### codes d'erreur / status codes
* +++ http://racksburg.com/choosing-an-http-status-code/
* http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html
* carte graphique : http://viswaug.wordpress.com/2008/11/26/http-header-status/

### construction d'une URL
* avec ou sans www ?
  * +++ http://www.yes-www.org/
  * http://www.tricksbag.com/domain-name-with-without-www-seo/
  * https://github.com/vincentwoo/connect-no-www
* / ou pas slash ?
  * du point de vue SEO http://googlewebmastercentral.blogspot.fr/2010/04/to-slash-or-not-to-slash.html
  * http://magicseoball.com/non-trailing-slash-urls-redirect/

### Résumé des paramètres

```
champ               requête                   réponse           change la requête ? (cache)
url                                                             OUI !
paramètres                                                      OUI !
H Content-Range                               'items 0-10/100'  OUI ! XXX (see also 'vary')
H Accept            application/xhtml+xml,...
H Accept-Language   en-US
H User-Agent        Mozilla/5.0...
H Accept-Encoding   gzip, deflate
H Proxy-Connection  Keep-Alive
H Host              microsoft.com
```

### Content type
http://apple.stackexchange.com/questions/136884/safari-appending-exe-to-the-end-of-pdf

### cache
* http://www.mobify.com/blog/beginners-guide-to-http-cache-headers/
* https://www.mnot.net/cache_docs/

Basic headers:
```
cache-control
cache-control: private, max-age=0, no-cache, no-store
               private | public --> private = specific to the end user and should not be cached (NOT for security)
               no-cache --> caches should revalidate this resource every time, typically using the "etag"
               no-store --> caches should not store this response, designed for sensitive infos
               max-age  --> overrides the "expires" header, max-age, in seconds, when an asset is expired
               s-maxage --> "shared cache" (= CDN) max-age, overrides both max-age and expires header
               must-revalidate
               no-transform
               proxy-revalidate

expires
expires: Thu, 01 Dec 1983 20:00:00 GMT
     Try to avoid setting the value to more than one year out as that breaks the specification

etag

vary
vary: Accept-Encoding
vary: User-Agent
     lets the caches know which of the headers to use to figure out if they have a valid cache for a request

Last-Modified
```

* http://blog.cloudfour.com/should-i-remove-etags-from-my-headers/ ?
* http://www.yuiblog.com/blog/2007/01/04/performance-research-part-2/



## code

### javascript
* module node http
* [[express.js]]

### C++
Voir aussi [[pion]]
* http://prog-xp.blogspot.co.uk/2011/01/creating-simple-web-server-with-pion.html
* http://prog-xp.blogspot.co.uk/2011/01/performing-http-post-request-on-distant.html

## à trier
...