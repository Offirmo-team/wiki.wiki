**H**yper**T**ext **M**arkup **L**anguage, le [[langage de balisage]] majoritairement utilisé pour représenter une page web.

Voir aussi : [[css]], [[javascript]], [[développement web]], [[appli web]], [[http]]...


## Introduction

Références :
* +++ https://allthetags.com/   <strike>http://joshduck.com/periodic-table.html</strike>
* HTML periodical table https://codepen.io/huijing/full/wOXzNx
* https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5/HTML5_element_list
* http://html5doctor.com/
* Component APIs
  * https://developers.google.com/web/fundamentals/web-components/shadowdom https://web.dev/declarative-shadow-dom/
  * https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_templates_and_slots
  * https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_custom_elements

HTML5
* http://www.html5rocks.com
* http://www.alsacreations.com/article/lire/750-HTML5-nouveautes.html
* http://fr.wikipedia.org/wiki/HTML5


## Sécurité

### iframes

Attacks:
* side-channel leak https://www.evonide.com/side-channel-attacking-browsers-through-css3-features/


### sub-windows
* https://dev.to/ben/the-targetblank-vulnerability-by-example
* https://mathiasbynens.github.io/rel-noopener/

NON ! `window.open(url)`

OUI :
```
// Needed for Security (removing access to window.opener on destination page)
const newWindow = window.open()
newWindow.opener = null
newWindow.location.replace(url)
```


## bases

### hyperliens / link / anchor
https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a

```html

<a href="foo.html" target="_blank">...</a>


<a download href="README.md">download</a>

```

## Structure
* https://css-tricks.com/how-to-section-your-html/
* https://bradleytaunt.com/html-like-1999/

### Head
* https://github.com/JonKaric/head
* https://css-tricks.com/explain-the-first-10-lines-of-twitter-source-code/

### Base template
* http://fr.html5boilerplate.com/
* http://blogs.sitepoint.com/a-basic-html5-template/
```html

<!doctype html>
<html>
  <head>
	<meta charset="utf-8">
	<title>Test CSS</title>
	<link rel="stylesheet" href="css/styles.css?v=1.0">
	<!--[if lt IE 9]>
	<script src="http://html5shiv.googlecode.com/svn/trunk/html5.js"></script>
	<![endif]-->
  </head>
  <body>
	<script src="js/scripts.js"></script>
  </body>
</html>
```
* http://msdn.microsoft.com/en-us/library/cc288325%28v=vs.85%29.aspx
* http://www.webdesignerdepot.com/2012/03/back-to-basics-how-to-code-an-html5-template/

### style guide
http://www.w3schools.com/html/html5_syntax.asp

### Combinations

Tables
https://developer.mozilla.org/en-US/docs/Web/HTML/Element/table

```jsx
<table style={{border: '1px solid orange'}}>
	<caption>Colors from CSS variable</caption>
	<thead>
		<tr>
			<th>CSS variable</th>
			<th>name</th>
			<th>foreground</th>
			<th>background</th>
		</tr>
	</thead>
	<tbody>
		{COLORS_VARS_RADIX.map(radix => {
			const css_var = `--o⋄color__` + radix
			return (
				<tr>
					<td className="o⋄font⁚roboto-mono">{ css_var }</td>
					<td>{ radix }</td>
					<td style={{color: `var(${css_var})`}}>foreground</td>
					<td style={{backgroundColor: `var(${css_var})`}}>background</td>
				</tr>
			)
		})}
	</tbody>
</table>
```

Details
```html
<details>
	<summary>expand me...</summary>
	<p>Hello, world!</p>
</details>
```

Definition
```html
<dl><dt>Term</dt><dd>Definition...</dd></dl>
```

Listes: ol, ul

## Chargement d'une page

* "Script-injected Async Scripts Considered Harmful" http://dailyjs.com/2014/05/21/async-scripts/

1. Chargement du html
1. Parsing du head...
  1. Chargement des scripts et CSS, + ou - en parallèle
1. ...



## syntaxe

### balises

Le HTML est un langage structuré et sémantique. Une page web doit donc être écrite en se focalisant sur le contenu uniquement : titre, parties, séquence de paragraphes... et non sur l'apparence. Le rendu visuel d'une page web est le rôle d'autres technologies comme [[CSS]].

`
/* tags HTML5 qui se comportent comme des blocs */
, canvas, datagrid, datalist, details,  { display: block; }
/* tags de type en ligne */
abbr, eventsource, mark, meter, time, progress, output, bb { display:inline; }
`
-> Si seulement c'était si simple ! [[http://www.alsacreations.com/article/lire/626-impact-rendu-indentation-code.html Impact sur le rendu de la mise en forme du code HTML]]

### balises sémantiques
http://playground.html5rocks.com/#semantic_markup
* **main** https://developer.mozilla.org/en-US/docs/Web/HTML/Element/main
* **article** + **header**, **section** : article représente un texte indépendant, une portion de contenu, comme par exemple un article de journal, de blog ou de forum
* **aside** est destiné au contenu tangentiel, une sorte de bonus au contenu principal, que ce soit pour un article ou l'ensemble d'un document HTML.
* **dialog**
* **figure**
* **header** / **hgroup**, **footer**
* **menu**
* **nav / ul**
* **h1...h6**
* **small/strong**
* **em** (emphasis)
* ...

#### balises "techniques"
* **img**
  * 2022 https://stackoverflow.blog/2022/03/28/picture-perfect-images-with-the-modern-element/
  * positionnement : http://www.htmlcodetutorial.com/images/_IMG_ALIGN.html
* **video** http://www.alsacreations.com/article/lire/1125-introduction-balise-video-html5-mp4-h264-webm-ogg-theora.html
* **audio**
* ...

#### Conteneurs discutés
* div
* span
* iframe
* ...

#### balise auto-fermantes: non !
http://stackoverflow.com/questions/3558119/are-self-closing-tags-valid-in-html5



## Intégration avec d'autres technos

### [[javascript]]
Voir page dédiée.

#### DOM Manipulation
http://youmightnotneedjquery.com/


### [[SVG]]
voir [[svg]]



## Recettes
* http://mdo.github.io/wtf-html-css/
* http://www.sitepoint.com/html5-full-screen-api

### navigation au clavier
http://jehiah.cz/a/tabindex

### favicones
https://realfavicongenerator.net

```html
   <!-- Fav and touch icons -->
   <link rel="apple-touch-icon-precomposed" sizes="144x144" href="../assets/ico/apple-touch-icon-144-precomposed.png">
   <link rel="apple-touch-icon-precomposed" sizes="114x114" href="../assets/ico/apple-touch-icon-114-precomposed.png">
     <link rel="apple-touch-icon-precomposed" sizes="72x72" href="../assets/ico/apple-touch-icon-72-precomposed.png">
                   <link rel="apple-touch-icon-precomposed" href="../assets/ico/apple-touch-icon-57-precomposed.png">
                                  <link rel="shortcut icon" href="../assets/ico/favicon.png">
```

* http://www.w3.org/2005/10/howto-favicon
* http://www.alsacreations.com/astuce/lire/59-icon-link-rel-favicon-ico-navigateur.html
* http://www.rw-designer.com/favicon
* http://www.sitepoint.com/favicon-a-changing-role/

### formulaires
* form https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form
* input = the building bloc https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/button
* pwd managers https://dashlane.github.io/SAWF/
* demos https://getbootstrap.com/docs/5.1/forms/overview/
* sign-in
  * https://web.dev/sign-in-form-best-practices/
  * https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/password

```html
<input type="email" placeholder="Enter email">
```
<input type="password" placeholder="Password" readonly>
<input type="text" placeholder="disabled !" disabled>

all HTML5 types :
* text
* password
* datetime-local
* date
* month
* time
* week
* number
* email
* url
* search
* tel
* color
* analyse: https://www.smashingmagazine.com/2019/01/html5-input-types/

```html
<input type="file">

<form action="">
   <label>
      <input type="radio" name="foo" id="optionsRadios1" value="option1" disabled>
      Option three is disabled
   </label>
   <label>
      <input type="radio" name="foo" id="optionsRadios2" value="option2" disabled>
      Option three is disabled
   </label>
</form>

<label>
  <input type="checkbox" value="" disabled>
  Option two is disabled
</label>



<textarea rows="3"></textarea>

<select multiple class="form-control">
 <option>1</option>
 <option>2</option>
 <option>3</option>
 <option>4</option>
 <option>5</option>
</select>

<button type="submit">Submit</button>
```

http://www.sitepoint.com/html5-forms-javascript-constraint-validation-api/

#### select
https://developer.mozilla.org/fr/docs/Web/HTML/Element/select

### alignement
Voir [[CSS]] ;)

### drag and drop
http://www.quirksmode.org/blog/archives/2009/09/the_html5_drag.html

### Ouvrir un lien dans un nouvel onglet
Attention faille de sécurité !
* http://stackoverflow.com/a/15551842/587407
* https://medium.com/@jitbit/target-blank-the-most-underestimated-vulnerability-ever-96e328301f4c
```html
<a href="github.com" title="fork" target="_blank" rel="noopener noreferrer">Fork on Github</a>
```


## Avancé

### Extension
* micro-formats http://microformats.org/wiki/microformats2
* meta-tags ???

### Compatibilité
What’s the Best Source for Browser Usage Stats? http://www.impressivewebs.com/browser-usage-stats/
* http://gs.statcounter.com/
* http://gs.statcounter.com/#mobile+tablet-browser-eu-monthly-201304-201404

* iOS 5 (iPad 1)
  * safari ?
* Android X
  * android navigator ?



## problèmes rencontrés
...


## à trier
* conformité http://validator.w3.org/check/referer
* https://developers.google.com/speed/libraries/devguide
* https://developers.google.com/webmasters/state-of-the-web/2005/classes?hl=fr
* HTML Includes That Work Today https://www.filamentgroup.com/lab/html-includes/
* tool https://github.com/jstrieb/urlpages