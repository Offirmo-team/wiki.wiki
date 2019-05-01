Voir aussi [[développement logiciel]]


## Techniques
* https://jvns.ca/blog/2017/03/20/blogging-principles/
* https://christianheilmann.com/2018/06/28/developer-relations-revelations-presenting-at-conference-is-much-more-than-your-talk/
* https://dev.to/helenanders26/how-to-rock-your-first-tech-talk-28pp
* https://dev.to/andrewbrown/how-to-put-on-f-cking-stunning-tech-talk-hacks-included-1poc

## Outils

## graphiques
* http://xkcdgraphs.com/

## carbon (affichage code)
https://carbon.now.sh/?bg=rgba(10,31,65,1)&t=solarized%20light&l=auto&ds=true&wc=true&wa=true&pv=48px&ph=32px&ln=false&code=const%2520pluckDeep%2520%253D%2520key%2520%253D%253E%2520obj%2520%253D%253E%2520key.split(%27.%27).reduce((accum%252C%2520key)%2520%253D%253E%2520accum%255Bkey%255D%252C%2520obj)%250A%250Aconst%2520compose%2520%253D%2520(...fns)%2520%253D%253E%2520res%2520%253D%253E%2520fns.reduce((accum%252C%2520next)%2520%253D%253E%2520next(accum)%252C%2520res)%250A%250Aconst%2520unfold%2520%253D%2520(f%252C%2520seed)%2520%253D%253E%2520%257Bii%250A%2520%2520%2520%2520return%2520res%2520%253F%2520go(f%252C%2520res%255B1%255D%252C%2520acc.concat(%255Bres%255B0%255D%255D))%2520%253A%2520acc%250A%2520%2520%257D%250A%2520%2520return%2520go(f%252C%2520seed%252C%2520%255B%255D)%250A%257D

### reveal.js
* site officiel https://github.com/hakimel/reveal.js/
* bonne prez http://www.framablog.org/index.php/post/2013/11/06/revealjs-alternative-libre-powerpoint

#### installation
Voir aussi [[git]] et particulièrement [[Git#Sous-modules]]

```bash
git init
git submodule add git@github.com:hakimel/reveal.js.git
```

#### techniques
...

#### impression
* https://github.com/hakimel/reveal.js#pdf-export
* http://stackoverflow.com/questions/23571270/reveal-js-print-to-pdf-only-prints-the-first-slide