Voir aussi [[analytics]], [[appli web]], [[google]]...

## Introduction

XXX Part of a family
* Google Analytics
* Universal Analytics
* Google Analytics 4
* Google Tag Manager https://tagmanager.google.com/

https://developers.google.com/analytics/

Important blogs
* https://www.analyticsmania.com/blog/
* https://www.simoahava.com/categories/#posts-list-analytics


## Security & privacy
* 2014 https://gu.illau.me/posts/privacy-and-google-analytics/


## Concepts

* Analytics
  * Universal Analytics
* Account
  * property (UA or GA4)
    * property identifier: Universal Analytics property ("UA-XXXXXXXX"), Google Analytics 4 property ("G-XXXXXXXX"), Google Ads ("AW-XXXXXXXX") or Floodlight ("DC-XXXXXXXX")
    * view
* data layer https://developers.google.com/tag-manager/devguide#datalayer


* variable `🧩(Auto-Event) -- Element Classes`
* trigger `⚡️(Click - All Elements) -- button.btn > span`
* tag `📡[UA]click a span in .btn`
* event
* account
* workspace
* environment


* UA = Universal Analytics
* GA4 = ,
* Google Tag Manager
  * gtm.js
* gtag.js = "global site tag" = a lib https://support.google.com/analytics/answer/9310895


## Utilisation

Test page: https://www.offirmo.net/hello-world-google-analytics-4/index.html




### analytics.js
* https://developers.google.com/analytics/devguides/collection/analyticsjs/
  * +++ https://developers.google.com/analytics/devguides/collection/analyticsjs/debugging
  * https://developers.google.com/analytics/devguides/collection/analyticsjs/sending-hits
  * https://developers.google.com/analytics/devguides/collection/analyticsjs/command-queue-reference
  * https://developers.google.com/analytics/devguides/collection/analyticsjs/field-reference
  
```html
<!-- Google Analytics -->
<script>
// https://developers.google.com/analytics/devguides/collection/analyticsjs/#alternative_async_tag
window.ga=window.ga||function(){(ga.q=ga.q||[]).push(arguments)};ga.l=+new Date;
ga('create', 'UA-XXXXX-Y', 'auto');
ga('send', 'pageview');
</script>
<script async src='https://www.google-analytics.com/analytics.js'></script>
<!-- End Google Analytics -->
```

```js
[trackerName.][pluginName:]methodName

// create MUST be the first called
ga('create', 'UA-XXXXX-Y', 'auto')

// then meta config
// https://developers.google.com/analytics/devguides/collection/analyticsjs/tasks
if (CHANNEL !== 'prod') {
	ga('set', 'sendHitTask', null)
	if (overrideHook('should_trace_ga', false)) window.ga_debug = { trace: true }
}

// then app config
ga('set', 'dataSource', 'web/app/crm')
ga('set', 'userId', 'as8eknlll')
ga('set', 'appName', 'My App');
ga('set', 'appId', 'com.company.app');
ga('set', 'appVersion', '1.2');

ga(function(tracker) {
  console.log('ga loaded!', tracker.get('clientId'))
})

// then events
ga('send', 'pageview', page) 
ga('send', 'event', { eventCategory, eventAction, eventLabel, eventValue })
ga('send', 'social', { socialNetwork, socialAction, socialTarget })
ga('send', 'timing', { timingCategory, timingVar, timingValue, timingLabel })


ga('send', 'pageview')

// https://developers.google.com/analytics/devguides/collection/analyticsjs/sending-hits
ga('send', 'event', 'click', 'download-me', {transport: 'beacon'})
ga('send', 'event', {
  // https://stackoverflow.com/a/44169396/587407
  'eventCategory': 'Category', // describe the context where the event occurs  downloads | basket | game | ops
  'eventAction': 'Action', // What the Event does, from the user's point of view. For example: "Load More posts via Ajax", "Launch User Registration", "Subscribe to Newsletter". In the example of a video player it could be : "start playback", "stop playback", "move playhead timeline"
  'eventValue': 55, // Must be an integer
  'eventLabel': 'Label' // How the Event is formulated. Also useful if the same action can be made in different places in the same context. For instance: "Load More/ Lifestyle Posts", "Load More/ Music Posts". In the example of a video player it could be : "play", "stop", "move playhead timeline to 00:39 seconds" ...
})
ga('send', {
  hitType: 'event',
  eventCategory: 'Video',
  eventAction: 'play',
  eventLabel: 'cats.mp4'
})
ga('send', 'event', 'Video', 'play', 'cats.mp4');
ga(function(tracker) {
  tracker.send('event', 'Video', 'play', 'cats.mp4');
})
ga('send', 'event', 'Signup Form', 'submit', {
    hitCallback: function() {
      form.submit();
    }
  })

ga('send', 'social', {
  'socialNetwork': 'facebook',
  'socialAction': 'like',
  'socialTarget': 'http://foo.com'
})
ga('send', 'timing', {
  'timingCategory': 'category',
  'timingVar': 'lookup',
  'timingValue': 123
})
ga('send', 'exception', {
  'exDescription': 'DatabaseError'
})
ga('send', 'exception', {
  'exFatal': true
})

ga('set', 'dimension14', 'Sports');
ga('set', 'metric7', 47);

// special fields:
// https://developers.google.com/analytics/devguides/collection/analyticsjs/events
// transport: 'beacon'
ga('send', 'event', 'click', 'download-me', {transport: 'beacon'})
// Sends an event hit for the tracker named "myTracker" with the
// following category, action, and label, and sets the nonInteraction
// field value to true.
ga('send', 'event', 'link', 'click', 'http://example.com', {
  nonInteraction: true
})
```

* https://css-tricks.com/learning-use-google-analytics-effectively-codepen/
* http://googledevelopers.blogspot.fr/2016/02/introducing-autotrack-for-analyticsjs.html
* 2016 robust usage https://hacks.mozilla.org/2016/01/google-analytics-privacy-and-event-tracking/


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
	ga('set', 'anonymizeIp', true);
</script>
<!-- End Google Analytics -->
```
Pour autotrack : https://github.com/googleanalytics/autotrack

#### Utilisation
* https://developers.google.com/analytics/devguides/collection/analyticsjs/command-queue-reference#send
* https://developers.google.com/analytics/devguides/collection/analyticsjs/field-reference
```js
ga('send', {
  'hitType': 'pageview',
  'page': '/app/' + panel_id,
});

ga('set', 'language', i18n_messages.locale);

ga('send', {
  hitType: 'event',
  eventCategory: 'Gameplay',
  eventAction: 'play',
  eventLabel: 'play',
});

ga('send', 'social', {
  socialNetwork: 'facebook',
  socialAction: 'visit',
  socialTarget: 'http://foo.com'
});

ga('send', 'exception', {
  exDescription: 'DatabaseError',
  exFatal: true
});

ga('set', 'nonInteraction', true); ??

```

### gtag.js

https://developers.google.com/analytics/devguides/collection/gtagjs

```html
<!-- Global site tag (gtag.js) - Google Analytics -->
<script>
  // https://developers.google.com/analytics/devguides/collection/gtagjs#install_the_global_site_tag
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'GA_MEASUREMENT_ID');
</script>
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<!-- End Google Analytics -->
```
## Avancé

### server
https://github.com/peaksandpies/universal-analytics

### beacon
* https://developers.google.com/beacons/get-started
* https://www.wordstream.com/blog/ws/2018/10/04/beacon-technology
* https://developer.mozilla.org/en-US/docs/Web/API/Beacon_API


## Problèmes rencontrés

### tracking protection
https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Privacy/Tracking_Protection

### undefined
https://www.simoahava.com/gtm-tips/click-variables-undefined/
