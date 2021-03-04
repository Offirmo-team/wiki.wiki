Voir aussi [[html]], [[css]]

## Introduction
* advocacy
  * 2021 https://www.eisfunke.com/article/svg-the-good-the-bad-and-the-ugly.html
  * http://sarasoueidan.com/blog/svg-vs-gif/


## Intégration

### html

Pb: I'm trying to dynamically insert SVGs via javascript. However they simply aren't showing up<br>
R: Jack: This exact thing has confused me before. You need to give <svg> elements a namespace in JS for some reason. Try creating the element like:
```js
document.createElementNS('http://www.w3.org/2000/svg', 'svg')
```


## Techniques
http://www.der-schepp.de/css-masking/mouse.html


## [[Inkscape]]
...


## à trier
* http://svground.fr/main.php
* http://stackoverflow.com/questions/11879836/firefox-not-anti-aliasing-scaled-background-svg
* http://stackoverflow.com/questions/10973339/modifying-svg-attributes-with-javascript-has-no-effect
* http://codepen.io/eltonmesquita/post/svg-a-little-about-my-experience
* http://alistapart.com/article/practical-svg
