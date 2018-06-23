Voir aussi [[google analytics]]

## Introduction
https://philipwalton.com/articles/how-we-track-pageviews-is-all-wrong/

## Security
* PII
* DoS


## Concepts

* An object is the fundamental unit of a product.  For Jira, it is an issue. For Confluence, it's a page. For Stride, it's a message.
* A container is something that holds objects. For Jira, it is a project. For Confluence, it's a space. For Stride, it's a room or conversation.

Event Types
* **Screen** Fire when a user navigates to a particular screen, tab, drawer, modal, or inline-dialog
* **UI** Fire when a user interacts with a user interface element such as a button, text field, and link
* **Track** Fire when an actor successfully completes a product action such as creating a Jira issue or viewing a Confluence page
* **Operational** Fire when a user triggers an internal UI component event such as its initialisation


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
