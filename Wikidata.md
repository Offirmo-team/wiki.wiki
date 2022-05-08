Un projet d' [[open data]]. Voir aussi [[Wikipédia]], [[Mediawiki]]...

https://www.wikidata.org/

## Introduction
> "Wikidata is a free linked database that can be read and edited by humans and machines."

> **Wikipedia** is for encyclopedia content, **Wikimedia Commons** is a repository of media files, and **Wiktionary** provides definitions and lexical information about words.
>
> In **Wikidata**, the focus is structured data.
>
> This makes it possible for humans and computers alike to use the data. Structured data also opens up a whole lot of amazing opportunities you'll learn more about at a later point. 

Demo: https://www.wikidata.org/wiki/Q42

1. https://www.wikidata.org/wiki/Wikidata:Introduction
1. https://www.wikidata.org/wiki/Wikidata:Tours

* +++ http://fr.slideshare.net/_Emw/an-ambitious-wikidata-tutorial
* ++ http://fr.slideshare.net/_Emw/wikidata-for-libraries-and-archives slides 38, 45

* https://www.wikidata.org/wiki/Wikidata:Glossary
* https://www.wikidata.org/wiki/Wikidata:Contribute
* https://www.wikidata.org/wiki/Help:Contents
* https://www.wikidata.org/wiki/Help:FAQ

Voir aussi :
* https://en.wikipedia.org/wiki/Resource_Description_Framework
* Concurrence de Google https://en.wikipedia.org/wiki/Knowledge_Graph
  * Freebase https://plus.google.com/109936836907132434202/posts/bu3z2wVqcQc
* OWL 2 Web Ontology Language https://www.w3.org/TR/owl-primer/



## Concepts
* https://www.wikidata.org/wiki/Wikidata:Glossary
* référence https://www.mediawiki.org/wiki/Wikibase/DataModel

![wikidata_statement svg](https://cloud.githubusercontent.com/assets/603503/12874159/7a25b2fc-cdce-11e5-8c5e-8baecd109ea0.png)

### item (Q)
...

### property (P), value
* https://www.wikidata.org/wiki/Wikidata:List_of_properties
* https://www.wikidata.org/wiki/Special:ListProperties

...

### claim
A claim is a triplet :
* Item --> property --> value
* Item  : property   =  value
* ex. Douglas Adams : occupation = author

### Statement
= claim + Reference + Rank

### Qualifiers
Qualifiers are properties used on claims rather than items

Ex. "en 1860", à propos du claim "Yonkers : population = 12,733”

### ranks
Ranks – Preferred, normal, deprecated – Useful to mark outdated claims

### references
References – Source of claim; provenance – “... stated in (P248) 1860 United States Census”

### [[SPARQL]]
Voir page [[SPARQL]]


## Utilisation

Need to get confirmed! https://www.wikidata.org/wiki/Wikidata:Protection_policy

https://www.wikidata.org/wiki/Wikidata:How_to_use_data_on_Wikimedia_projects

### API
https://www.wikidata.org/wiki/Wikidata:Data_access

### Mediawiki
* https://www.wikidata.org/w/api.php
* REST https://rest.wikimedia.org/

### WDQ
* https://wdq.wmflabs.org/
* https://wdq.wmflabs.org/api_documentation.html

### WDQS / SPARQL
* outil https://query.wikidata.org/
* https://www.mediawiki.org/wiki/Wikidata_query_service/User_Manual#SPARQL_endpoint
* https://www.blazegraph.com/whitepapers/TUE_0830_Haase_Peter_Norton_Barry_Vrandecic_Denny_COLOR_8067.pdf

### Dump
* https://www.wikidata.org/wiki/Wikidata:Database_download



## libs
https://www.wikidata.org/wiki/Wikidata:Tools/For_programmers

### node.js
* https://www.npmjs.com/package/@entitree/helper
* https://github.com/maxlath/wikidata-sdk
* liens ici https://github.com/inventaire/inventaire
* https://github.com/cwrc/wikidata-entity-lookup

```
npm install wikidata-sdk
```

## Outils

Officiel
* https://query.wikidata.org/
* https://www.wikidata.org/wiki/User:Wikyvema
* Dumps : http://dumps.wikimedia.org/wikidatawiki/

Non-officiel
* +++ Wikidata Query editor http://wdq.wmflabs.org/wdq/
* +++ Wikidata Query API http://wdq.wmflabs.org/api_documentation.html
* +++ Reasonator https://reasonator.toolforge.org/
* Autolist 2 https://autolist.toolforge.org/index.php
* Wikidata query http://wdq.wmflabs.org/


## à trier
* https://github.com/mcollina/levelgraph
* https://github.com/Level/levelup
* http://leveldb.org/