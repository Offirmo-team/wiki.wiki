*BeautifulSoup* est un outil de parsing de HTML pour [[python]]. http://www.crummy.com/software/BeautifulSoup/documentation.html#Advanced%20Topics

Note : BeautifulSoup détecte automatiquement l'encodage et l'interprète correctement

* soup
  * on crée une soupe à partir d'une chaîne contenant le code HTML : soup = BeautifulSoup(dataString)
  * on peut indenter correctement une soupe à l'aide de prettify : soup.prettify()
  * parcours : (retourne un tag ou une chaîne)
    * contents[]
    * nom de la balise : .a, .div, .body, etc.
    * positionnement : next, nextsibling,
    * .string si possible
    * .find() .findAll()
    * ['id'] ['class'] etc.
    * soup('td', width="90%")
* tag
