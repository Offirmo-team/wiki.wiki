Voir aussi [[html]], [[css]]

## Introduction

* advocacy
  * 2021 https://www.eisfunke.com/article/svg-the-good-the-bad-and-the-ugly.html
  * http://sarasoueidan.com/blog/svg-vs-gif/


## Usage
* 2021 https://vecta.io/blog/best-way-to-embed-svg
  * (disagree, pro & cons with "use")
* 2016 http://codepen.io/eltonmesquita/post/svg-a-little-about-my-experience

### syntaxe
* +++ http://alistapart.com/article/practical-svg ALSO FULL BOOK https://practical-svg.chriscoyier.net/chapter/practical-svg-ebook-3/
* official doc https://developer.mozilla.org/en-US/docs/Web/SVG
* viewport (width, height) vs. viewbox, also WIDTH HEIGTH
* responsive SVG
* <foreignObject> ?? https://developer.mozilla.org/en-US/docs/Web/SVG/Element/foreignObject

#### groupage
* groupe = g https://developer.mozilla.org/en-US/docs/Web/SVG/Element/g
  * combo with [transform](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform) `<g transform="translate(x y)">`
* nested svg https://www.sarasoueidan.com/blog/mimic-relative-positioning-in-svg/


### Consommation

#### directly in html
* Getting Started with Inline SVG https://speckyboy.com/inline-svg/
* https://yuanchuan.dev/flip-invert-reverse

Pb: I'm trying to dynamically insert SVGs via javascript. However they simply aren't showing up<br>
R: Jack: This exact thing has confused me before. You need to give <svg> elements a namespace in JS for some reason. Try creating the element like:
```js
document.createElementNS('http://www.w3.org/2000/svg', 'svg')
```

#### React
* into components https://react-svgr.com/docs/ecosystem/
* into DOM https://dev.to/shubhamjain/a-better-way-to-use-svgs-1mg9



## Avancé
* ++ all the articles https://www.sarasoueidan.com/tags/svg/index.html
* https://www.smashingmagazine.com/2014/03/rethinking-responsive-svg/
* https://schepp.dev/posts/css-masking/

### Animation
* libs
  * greensock
  * https://www.svgator.com/
  * http://snapsvg.io/
* https://www.smashingmagazine.com/2014/11/styling-and-animating-svgs-with-css/
* https://frontendmasters.com/courses/svg-essentials-animation/


## Outils

[[Inkscape]] https://inkscape.org/

online
* https://www.svgviewer.dev/
* https://svg.wtf/


## à trier
* http://stackoverflow.com/questions/11879836/firefox-not-anti-aliasing-scaled-background-svg
* http://stackoverflow.com/questions/10973339/modifying-svg-attributes-with-javascript-has-no-effect
* https://riccardoscalco.it/textures/ SVG patterns for Data Visualization
* https://yoksel.github.io/svg-gradient-map/#/
* logo animé https://svgartista.net/