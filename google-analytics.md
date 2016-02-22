Voir aussi [[appli web]], [[google]]...

## Introduction
https://developers.google.com/analytics/


## Utilisation
* https://developers.google.com/analytics/devguides/collection/analyticsjs/
* http://googledevelopers.blogspot.fr/2016/02/introducing-autotrack-for-analyticsjs.html

### Initialisation (create)
* https://developers.google.com/analytics/devguides/collection/analyticsjs/field-reference
```html
<!-- Google Analytics -->
<script>
	(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
		(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
		m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
	})(window,document,'script','//www.google-analytics.com/analytics.js','ga');
	
	ga('create', 'UA-70800748-1',{
		// https://developers.google.com/analytics/devguides/collection/analyticsjs/field-reference
		siteSpeedSampleRate: 50,
		cookieDomain: 'auto'
	});
	ga('require', 'autotrack'); // https://github.com/googleanalytics/autotrack
	ga('send', 'pageview');
</script>
<!-- End Google Analytics -->
```
Pour autotrack : https://github.com/googleanalytics/autotrack

### Utilisation
* https://developers.google.com/analytics/devguides/collection/analyticsjs/command-queue-reference#send
* https://developers.google.com/analytics/devguides/collection/analyticsjs/field-reference
```js
ga && ga('send', {
  hitType: 'event',
  eventCategory: 'UX',
  eventAction: 'pageview',
  eventValue: '/app/' + panel_id,
});

ga && ga('set', 'language', i18n_messages.locale);

ga && ga('send', {
  hitType: 'event',
  eventCategory: 'Gameplay',
  eventAction: 'play',
  eventLabel: 'play',
});

ga && ga('send', 'social', {
  socialNetwork: 'facebook',
  socialAction: 'visit',
  socialTarget: 'http://foo.com'
});

ga && ga('send', 'exception', {
  exDescription: 'DatabaseError',
  exFatal: true
});

ga && ga('set', 'nonInteraction', true); ??

```


## Avancé
...


## Problèmes rencontrés
...