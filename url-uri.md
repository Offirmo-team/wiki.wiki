Voir aussi [[nom de domaine]], [[hypermedia]]...

## Intro
related to naming...

### Concepts

#### Quick concepts:
* **origin** https://developer.mozilla.org/en-US/docs/Web/API/URL/origin
  * (for http: or https:) = `scheme` + `//` + `domain` + `:` + `port`
  * critical for **cross origin**
* **domain**
  * **suffix** https://publicsuffix.org/


#### Detailed concepts:
* **resource**
  * a resource can be anything that has identity, such as a document, an image, or a service
  * a resource doesn't have to be retrievable or accessible (ex. namespace)
  * https://en.wikipedia.org/wiki/Resource_Description_Framework
  * can be real (book) or digital https://en.wikipedia.org/wiki/Digital_object_identifier
  * "Web architects must understand that resources are just consistent mappings from an identifier to some set of views on server-side state. If one view doesn’t suit your needs, then feel free to create a different resource that provides a better view (for any definition of “better”). These views need not have anything to do with how the information is stored on the server, or even what kind of state it ultimately reflects. It just needs to be understandable (and actionable) by the recipient." (Roy Fielding https://roy.gbiv.com/untangled/2008/paper-tigers-and-hidden-dragons )
* **identifier** https://www.sciencedirect.com/topics/computer-science/resource-identifier
  * persistent = long-lasting reference to a document, file, web page, or other object
* **URI** = _Uniform Resource Identifier_ https://en.wikipedia.org/wiki/Uniform_Resource_Identifier
  * a character string that identifies a resource
    * examples `mailto:santa@northpole.org` `file:///C:/foo.html`
  * +++ https://datatracker.ietf.org/doc/html/rfc3986
    * "transcription" characters are restricted to a subset of ASCII
    * Identification vs. Interaction
    * hierarchical (tree) with `/`
  * The format of URIs allows various more specialized kinds of resource identifiers to be incorporated into the URI space of identifiers
  * URI = scheme ":" ["//" authority] path ["?" query] ["#" fragment]
    * **scheme** = names a particular way of identifying a certain kind of resource, such as mailto for email addresses or file for file names.
      * known schemes https://www.iana.org/assignments/uri-schemes/uri-schemes.xhtml
      * Apple URL schemes https://developer.apple.com/library/archive/featuredarticles/iPhoneURLScheme_Reference/Introduction/Introduction.html
    * **scheme-specific part** = The second part of a URI, separated from the first part by a colon. It is a resource identifier consistent with the scheme in the first part, as in the URIs
      * **authority** = [userinfo "@"] host [":" port] https://developer.mozilla.org/en-US/docs/Web/URI/Authority
      * **path**
        * beware of path traversal!
      * **query** "query component"
        * **IN SCOPE of the scheme** so the scheme MAY define its format, **but http doesn't**
        * https://stackoverflow.com/a/39294675/587407
        * http: not defined, often KV store but not always: implicit booleans, redefinitions = array etc.)
        * a possible definition: https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams
        some known: `ref`, `utm_*` https://en.wikipedia.org/wiki/UTM_parameters
      * **fragment** https://developer.mozilla.org/en-US/docs/Web/URI/Fragment
        * **NOT** in scope of scheme
        * https://developer.mozilla.org/en-US/docs/Web/URI/Fragment/Text_fragments
  * **URI _cascade_** = URI can be absolute or relative, hence need for resolution
    1. Default Base URI (application-dependent)
    1. URI used to retrieve the entity
    1. Base URI of the encapsulating entity
    1. Base URI embedded in content
    1. relative-reference
  * **URI _normalization_** https://en.wikipedia.org/wiki/URI_normalization
  * "Cool URIs for the Semantic Web" https://www.w3.org/TR/cooluris/
  * encoding https://en.wikipedia.org/wiki/Percent-encoding
  * "URI design" https://www.w3.org/Provider/Style/URI
* **IRI** = Internationalized Resource Identifier https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier
  * URI with a bigger character set 
* **URN** = Uniform Resource Name https://en.wikipedia.org/wiki/Uniform_Resource_Name
  * = URI with the specific `urn:` schem
  * = identifies a resource by name in a particular namespace. For example, in the [International Standard Book Number](https://en.wikipedia.org/wiki/International_Standard_Book_Number) (ISBN) system, ISBN 0-486-27557-4 identifies a specific edition of the [William Shakespeare](https://en.wikipedia.org/wiki/William_Shakespeare) play [Romeo and Juliet](https://en.wikipedia.org/wiki/Romeo_and_Juliet). The URN for that edition would be urn:isbn:0-486-27557-4. However, it gives no information as to where to find a copy of that book. (not URL = locator)
* **URC** (never adopted) https://en.wikipedia.org/wiki/Uniform_Resource_Characteristic
* **URL** = uniform resource **locator** https://en.wikipedia.org/wiki/URL
  * = one type of URI which provide a means of locating and retrieving information resources on a network
    * protocol
      * custom https://developer.mozilla.org/en-US/docs/Web/API/Navigator/registerProtocolHandler
  * A URN is analogous to a person's name, while a URL is analogous to their street address
  * data URLs https://developer.mozilla.org/en-US/docs/Web/URI/Schemes/data
  * javascript URLs (not recommended) https://developer.mozilla.org/en-US/docs/Web/URI/Schemes/javascript
  * object URLs (file API) https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL_static
  * "bare" urls = the URL with no other information https://en.wikipedia.org/wiki/Wikipedia:Bare_URLs
  * "clean" URLs https://en.wikipedia.org/wiki/Clean_URL
    * slug, short, pretty or fancy URLs
  * URL **rewriting** https://en.wikipedia.org/wiki/Rewrite_engine
  * **PURL** https://en.wikipedia.org/wiki/Persistent_uniform_resource_locator https://purl.archive.org/
  * tool -- URL **verification** "launch engine" https://launch.epi.app/launch
  * tool -- **redirect checker** https://www.redirectchecker.org/
* **hyperlink** https://en.wikipedia.org/wiki/Hyperlink
  * legal issues! https://en.wikipedia.org/wiki/Copyright_aspects_of_hyperlinking_and_framing
  * hyper text transfer protocol https://en.wikipedia.org/wiki/HTTP
* **link**
  * citation https://en.wikipedia.org/wiki/Citation
  * anchor https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a
  * link **element** https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link
  * link **rot** https://en.wikipedia.org/wiki/Wikipedia:Link_rot
  * permalink = a URL that is intended to remain unchanged for many years into the future, yielding a hyperlink that is less susceptible to link rot https://en.wikipedia.org/wiki/Permalink
  * **skip** link https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a#skip_links
  * **fat** link = point to multiple resources
  * **deep** link = link to a sub-rsrc ex. Google Images
  * link **relation** https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel
    * = descriptive attribute attached to a hyperlink in order to define the type of the link, or the relationship between the source and destination resources
    * a bit messy
    * can be combined
    * full list https://www.iana.org/assignments/link-relations/link-relations.xhtml
    * notable:
      * nofollow, ugc, sponsored https://en.wikipedia.org/wiki/Nofollow
      * alternate Alternate representations of the current document
      * author = Author of the current document or article.
      * bookmark = Permalink for the nearest ancestor section.
      * external = The referenced document is not part of the same site as the current document. can be used with attribute selectors to style external links in a way that indicates to the user that they will be leaving the current site.
      * me = Indicates that the current document represents the person who owns the linked content.
      * next/prev = Indicates that the current document is a part of a series and that the next/prev document in the series is the referenced document
      * help = Link to context-sensitive help. default cursor will be help instead of pointer.
      * terms-of-service, privacy-policy
  * content negotiation https://en.wikipedia.org/wiki/Content_negotiation
  * webmention protocol https://en.wikipedia.org/wiki/Webmention
* related websites https://developers.google.com/privacy-sandbox/3pcd/related-website-sets
* **origin**
  * **same** origin
  * **cross** origin
* **[[domaine|nom de domaine]]**
  * **sub**domain
  * **suffix**
    * **public** suffix list
* attribution https://wicg.github.io/attribution-reporting-api/?sjid=5871821160398133867-AP#monkeypatch-attributionsrc




## flavors

### ARI  Archetypal Resource Identifier

https://epiarc.org/concepts


## tools

- https://radar.cloudflare.com/scan


## TOSORT

Amazon identifier


AI hallucinated URLs = 404


TODO https://developer.apple.com/library/archive/featuredarticles/iPhoneURLScheme_Reference/Introduction/Introduction.html#//apple_ref/doc/uid/TP40007899



