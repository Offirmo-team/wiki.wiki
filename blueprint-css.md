Un "framework" CSS léger. http://www.blueprintcss.org/

**XXX Utiliser plutôt [[bootstrap css]] !**

## Introduction
Blueprint est un ensemble de feuilles de style qui constituent une bonne base sur laquelle développer ses propres feuilles de style. De nombreux éléments sont pré-configurés.

## Utilisation
* HTML pur :
```html
<!-- blueprint -->
<link rel="stylesheet" href="stylesheets/blueprint/screen.css" type="text/css" media="screen, projection">
<link rel="stylesheet" href="stylesheets/blueprint/print.css" type="text/css" media="print">
<!--[if lt IE 8]>
   <link rel="stylesheet" href="stylesheets/blueprint/ie.css" type="text/css" media="screen, projection">
<![endif]-->
```
* Rails :
```html
<!-- blueprint -->
<%= stylesheet_link_tag 'blueprint/screen', :media => 'screen, projection' %>
<%= stylesheet_link_tag 'blueprint/print',  :media => 'print' %>
<!--[if lt IE 8]>
   <%= stylesheet_link_tag 'blueprint/ie',  :media => 'screen, projection' %>
<![endif]-->
```
