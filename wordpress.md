Site officiel : http://fr.wordpress.org/

Voir aussi [[Hébergement d'un site associatif sur AWS]], [[apache]], [[mysql]].

Voir aussi [[installation wordpress manuelle pas à pas]]


## Introduction
http://premium.wpmudev.org/blog/no-stopping-wordpress/
...


## Sécurité
* http://blog.sucuri.net/2015/03/understanding-wordpress-plugin-vulnerabilities.html
* De base, bien sécuriser l'infra sous-jacente
* créer un deuxième compte admin avec un autre nom et supprimer l'original
* http://premium.wpmudev.org/blog/wordpress-security-exploits/
* WordPress Security Tips http://www.labnol.org/internet/improve-wordpress-security/24639/
* installer certains plugins de sécurité

## Hébergement
Voir [[Installation wordpress manuelle pas à pas]]

Checklist https://ithemes.com/2016/10/05/how-to-find-best-wordpress-host/


## Installation

### Réglages de base
* Things To Do After Installing Wordpress http://www.labnol.org/internet/wordpress-optimization-guide/3931/
* Permaliens : Comme c'est plus un site qu'un blog, changer la structure des permaliens à "Nom de l’article" dans "réglages" -> "permaliens"
* Discussion : Un utilisateur doit être enregistré et connecté pour publier des commentaires
  * Avatar par défaut : gravatar

### Création de compte
* un admin de secours avec un identifiant peu commun
* un utilisateur normal
* puis supprimer l'admin original

### Suppressions des exemples
Il y a un exemple :
* de page
* de post
* de commentaire (sur le post d'exemple)
Les supprimer car ils apparaissent dans les listes.

### Mise en page
Réorganiser les widgets.

### Divers
Il vaut mieux ensuite installer les extensions avant de faire autre chose.


## Utilisation

### contenu
* http://www.wpbeginner.com/plugins/how-to-add-a-featured-content-slider-in-wordpress/

### [[courriel]]
Si besoin, pour envoyer les mail, utiliser [[ssmtp]].

### Thèmes

Belle banque:
* http://themes.muffingroup.com/be/splash/

Utilisés :
* sydney http://demo.athemes.com/sydney/

Magazine
* https://www.elegantthemes.com/gallery/extra/


Banques
* http://wpmarmite.com/installer-theme-wordpress/
* bons thèmes http://www.creativebloq.com/web-design/free-wordpress-themes-712429
* 2015 http://premium.wpmudev.org/blog/best-100-free-wordpress-themes/

Business
* http://webriti.com/demo/wp/preview/?prev=healthcentre/
* http://demo.klasikthemes.com/klasikframework/
* http://themes.kadencethemes.com/virtue/
* http://demo.themegrill.com/spacious/
* https://wp-themes.com/enigma/
* https://wp-themes.com/lawyeria-lite/
* https://wp-themes.com/juridica/
* https://wp-themes.com/ultra/


## Extensions
* http://www.marevueweb.com/wordpress/plugin-wordpress/
* Les 6 extensions indispensables http://www.tanguy-nicolas.com/extensions-indispensables-blog-wordpress/
* (vieux) http://www.insidedaweb.com/wordpress-seo/plugins-wordpress/wordpress-top-100-plugins/

### Sécurité
* http://www.wordfence.com (inclus un limit login attempt like ?)
* ++ https://wordpress.org/plugins/better-wp-security/ (idem ? login attempt ?)

#### login
* Limit login attempts, Attention :
  * bien cocher correctement "derrière un proxy" si Amazon.
* https://wordpress.org/plugins/wpclef/

#### surveillance de fichiers
À ignorer :

```bash
statistiques/
wp-content/uploads/pb_backupbuddy/
wp-content/uploads/backupbuddy_temp/
wp-contenu/uploads/pb_backupbuddy/
wp-contenu/uploads/backupbuddy_backups/
```

### Akismet
Anti-spam. Installé par défaut. Gratuit, mais il faut s'inscrire pour avoir une clé, du genre :
```bash
d49b5ee258bd
```

### Email
* https://wordpress.org/plugins/wpmandrill/
* https://wordpress.org/plugins/check-email/

### WP-Syntax
+ WP-Syntax Download Extension

### À tester
* http://getonepager.com/
* https://wordpress.org/plugins/timeline-express/
* jetpack ? bof…
* WordPress SEO by Yoast ?
* ...

## Avancé

### WP-CLI
http://wp-cli.org/
* http://wp-cli.org/commands/

### traduction
* https://wpml.org/forums/topic/translate-data-from-get_theme_mod/#post-108638

### Vitesse
Testé :
* http://www.wordfence.com/introduction-to-wordfence-falcon-engine/ accélère réellement
Àtester
* https://wordpress.org/plugins/w3-total-cache/
à étudier
* ++ http://premium.wpmudev.org/blog/top-wordpress-caching-plugins/
* https://www.seedprod.com/how-to-make-wordpress-fast/
* http://wphostinghub.net/best-wordpress-hosting/
* http://www.wpsitecare.com/performance-of-7-top-wordpress-hosting-companies-compared/
* https://blogpascher.com/blog-2/blog-4-plugins-pour-accelerer-le-chargement-de-vos-pages
* http://premium.wpmudev.org/blog/6-lazy-load-plugins-to-make-your-wordpress-site-faster/

### à vérifier chez un hébergeur
* auto majs ?
* mail ?
* jetpack ?
* nom de domaine perso ?


## Problèmes rencontrés

### Import d'images et mises à jours automatiques impossibles
Le dossier de wordpress doit être accessible en écriture à l'utilisateur sous lequel est exécuté le code (www-data)

### Pages et administration blanches
Vu après une mise à jour. Il suffit de redémarrer le serveur apache : http://www.amenwiki.com/index.php/Comment_relancer_le_service_Apache_via_SSH

### permalinks 404
Il faut activer certains options dans la config de sites-availalable d'apache, notamment FollowSymLinks.

### jetpack ne veut pas s'installer
grr


## à tester
* https://www.elegantthemes.com/gallery/divi/
* https://twitter.com/wpbeginner
* http://www.wpbeginner.com/wp-tutorials/how-to-move-wordpress-to-a-new-host-or-server-with-no-downtime/
* https://wordpress.org/plugins/duplicator/
* 1ers plugins : https://wordpress.org/plugins/tags/security
* http://premium.wpmudev.org/blog/custom-google-fonts/
* http://www.wpbeginner.com/beginners-guide/how-to-add-a-paypal-donate-button-in-wordpress/
* http://www.wpbeginner.com/glossary/user-role/
* http://www.wpbeginner.com/wp-tutorials/how-to-increase-the-maximum-file-upload-size-in-wordpress/
* http://www.wpbeginner.com/wp-tutorials/how-to-optimize-your-wordpress-robots-txt-for-seo/
* http://www.wpbeginner.com/wp-themes/how-to-style-each-wordpress-post-differently/
* http://www.wpbeginner.com/glossary/multisite/
* http://pinegrow.com/wordpress-theme-builder.html
* http://premium.wpmudev.org/blog/smushing-awesome/
* https://wordpress.org/plugins/add-meta-tags/
* https://wordpress.org/plugins/nextgen-facebook/
* http://premium.wpmudev.org/blog/emulate-wordpress-front-end/
* http://premium.wpmudev.org/blog/notes-reminders-wordpress/
* http://premium.wpmudev.org/blog/admin-power-users/
* http://premium.wpmudev.org/blog/create-separate-blogs/
* http://premium.wpmudev.org/blog/customize-login-page/
* http://premium.wpmudev.org/blog/pro-sites-3-5/
* http://premium.wpmudev.org/blog/using-free-wp-themes/
* https://premium.wpmudev.org/blog/theme-modification-plugin/
* https://www.elegantthemes.com/gallery/divi/
* https://www.toptal.com/wordpress/bitbucket-wordpress-version-control