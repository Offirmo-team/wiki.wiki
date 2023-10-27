Voir aussi [[google analytics]]

## Introduction
https://philipwalton.com/articles/how-we-track-pageviews-is-all-wrong/

## Security
* PII
* DoS


## Concepts

### 

* `ref` = referral / referrer ~ `utm_source` but more generic
  * https://stackoverflow.com/questions/21457548/why-put-ref-in-url 
  * https://wip.co/posts/is-there-any-reason-to-use-ref-parameter-instead-of-utm-for-tracking-traffic-cfa96q
* Urchin Tracking Module (UTM) parameters = Google https://en.wikipedia.org/wiki/UTM_parameters  https://support.google.com/analytics/answer/1033863?hl=en
  * `utm_source` Identifies which site sent the traffic, and is a required parameter.  = `google  email  facebook`
  * `utm_medium` Identifies what type of link was used, such as cost per click or email  = `cpc  breaking-news social`
  * `utm_campaign` Identifies a specific product promotion or strategic campaign = `spring_sale  bear_prospecting  newlaws`
  * `utm_content` Identifies what specifically was clicked to bring the user to the site, such as a banner ad or a text link. It is often used for A/B testing and content-targeted ads = `independent_power  do-button1`
  * `utm_term` 

`https://wilderness.good.do/TriggerMER/RFAs/?utm_source=email&utm_medium=breaking-news&utm_campaign=newlaws&utm_content=do-button1`

`https://www.reampedenergy.com.au/go/re-bp/?utm_source=facebook&utm_medium=social&utm_content=independent_power&utm_campaign=bear_prospecting`
 
### in app
* An object is the fundamental unit of a product.  For Jira, it is an issue. For Confluence, it's a page. For Stride, it's a message. also: A specific type of content which has actions that can be performed on it. Objects live inside (and inherit their permissions from) a container.
* A container is something that holds objects. For Jira, it is a project. For Confluence, it's a space. For Stride, it's a room or conversation. Also: Something that holds objects. Object permissions are inherited from the container. For example, a project holds issues and a space holds pages. Ex. spaces, projects, rooms...
* A collection A set of objects from different products displayed in aggregate. Examples: JIRA Boards, JIRA filters

Event Types
* **Screen** Fire when a user navigates to a particular screen, drawer, modal, or inline-dialog
* **UI** Fire when a user interacts with a user interface element such as a button, text field, and link
* **Track** Fire when an actor successfully completes a product action such as creating a Jira issue or viewing a Confluence page.  Note that Track events indicate an action has occurred, not the intention to take an action. For example, clicking on a comment box is a UI event, but once the comment has been saved and created, that is a track event. Often need to fire a duplicate event, client side and server side.
* **Operational** Fire when a user triggers an internal UI component event such as its initialisation. They enable us to see the performance of UI components and optimise their loading patterns (e.g. lazy loading). These events are not used to measure user actions, but rather the performance of UI components.

Examples:
* screen
  * **grammar**: *user viewed* [someScreen]
  * screens: screen, modal, drawer, loader, inlineDialog (but not ~tab~) (tooltip?)
  * naming a screen: Entity Name + Source Type (ex. backlog screen) or action/verb + actionSubject + Source Type (ex. createIssueModal)
  * examples `viewed.some_screen` or `viewed siteAccessScreen`
* UI
  * **grammar**: *user performed* [action *on* actionSubject] *from* [source *in* object,container]
  * actions: clicked, scrolled, collapsed, expanded, dragStarted, pressed, selected, (viewed?)
  * action subject: button, link, textField, tooltip
  * examples `clicked link`, `shortcut pressed`
* track
  * **grammar**: [actor] *performed* [action *on* actionSubject] *from* [source *in* object,container]
  * actors: user, bots, system (ex. cron)
  * actions: created
  * action subject: comment (container / object / element / collection)
  * examples `created comment` (client side), `created comment` (server side), `app installed`, form submitted (client), profile updated,
* ops
  * **grammar**: *user performed* [action *on* actionSubject] *from* [source *in* object,container]
  * actions: initialised
  * action subject: editor
  * examples `repository pushed`, `token removeFailed`


Event
* name
* properties / attributes
  * common attributes ex. userId, tenantId, and userAge
    * env	Enum	Environment the product is running in	local, dev, staging, prod
    * product	String	Name of the product	jira, confluence, stride
    * subproduct	String	Name of the subproduct	platform, core, software, serviceDesk
    * version	String	Version of the product	1.0.0-6c475e82
    * origin	Enum	Platform family of the product	web, desktop, mobile, api, console, internal
    * platform	Enum	Platform of the product	web, ios, android, mac, windows, linux, connect, bot
    * userId	String	Unique identifier of the user	655362:bebc305d-2c06-4739-8aad-d93a3a662b0b
    * tenantIdType	Enum	System the tenantId belongs to	cloudId
    * tenantId
    * messageId	String	Unique identifier of event	ajs-de24fca5-2e2d-428b-9eab-37807bdb7cc6
    * anonymousId	String	Unique identifier assigned to user before they logged in	9143babf-2bcf-40f2-93c7-d6232410c7fc
    * timestamp	ISO-8601 date	Time user performed the action	2017-06-29T04:00:20.466Z
    * useragent	String	Browser's useragent	Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36
    * deviceId	String	Unique identifier for a mobile device	0BD566B4-C6F7-4230-8A5D-792A4952028B
    * device	String	Model name of physical device	iphone7,2
    * os	String	Operating system	 android, ios
    * osVersion	String	Operating system version	10


## Outils
* beacon https://www.smashingmagazine.com/2018/07/logging-activity-web-beacon-api/