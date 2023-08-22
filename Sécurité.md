Voir aussi [[développement logiciel]] et résumé [[Solutions de sécurité fullstack]]


## Introduction
* http://en.wikipedia.org/wiki/Computer_security
* vulgarisation https://www.mozilla.org/fr/teach/smarton/security/

Bases:
* OWASP https://owasp.org/
  * https://cheatsheetseries.owasp.org/index.html
* vulnérabilités: [CVSS = Common Vulnerability Scoring System](https://en.wikipedia.org/wiki/Common_Vulnerability_Scoring_System) and [SSVC = Stakeholder-Specific Vulnerability Categorization](TODO wiki)
  * CVSS calculator https://www.first.org/cvss/calculator/3.1



Real cases:
* 2022 hardware attack https://arstechnica.com/gadgets/2022/11/the-long-solder-heavy-way-to-get-root-access-to-a-starlink-terminal/
* 2021 https://it.slashdot.org/story/21/07/07/2355258/code-in-huge-ransomware-attack-written-to-avoid-computers-that-use-russian-says-new-report  https://unit42.paloaltonetworks.com/revil-threat-actors/
* 2021/05 https://it.slashdot.org/story/21/05/28/1730213/days-before-a-report-chinese-hackers-removed-malware-from-infected-networks
* 2020/12 https://thehackernews.com/2020/12/google-hacker-details-zero-click.html
* 2020/11 https://it.slashdot.org/story/20/11/12/209201/report-swiss-government-long-in-dark-over-cia-front-company  https://en.wikipedia.org/wiki/Crypto_AG  https://yro.slashdot.org/story/20/11/30/011258/report-claims-americas-cia-also-controlled-a-second-swiss-encryption-firm
* 2020/07 https://www.wired.com/story/inside-twitter-hack-election-plan/  https://www.wired.com/story/twitter-hacking-musk-obama-apple-biden-kanye/
* 2020 https://it.slashdot.org/story/20/04/17/1656226/clipboard-hijacking-malware-found-in-725-ruby-libraries
* 2020 https://news.slashdot.org/story/20/02/11/1444218/the-cia-secretly-bought-a-company-that-sold-encryption-devices-across-the-world-then-its-spies-read-everything
* 2019 https://macbidouille.com/news/2019/10/26/17-applications-contenant-un-cheval-de-troie-ont-ete-supprimees-de-lapp-store
* *cry* https://www.troyhunt.com/reckon-youve-seen-some-stupid-security-things-here-hold-my-beer/
* Chrome https://www.chromium.org/Home/chromium-security
* npm https://docs.npmjs.com/policies/security
* social https://motherboard.vice.com/en_us/article/qv34zb/how-i-socially-engineer-myself-into-high-security-facilities


## Pages spécialisées
* [[appli-web#sécurité]]
* [[navigateur#sécurité]]
* [[javascript#Sécurité]]


## Concepts
![pyramide-auth](https://cloud.githubusercontent.com/assets/603503/11169495/fdef1210-8bb9-11e5-9c22-7e75036ad939.png)

+++ discourse trust levels https://blog.discourse.org/2018/06/understanding-discourse-trust-levels/

hardware attacks

bit flips
https://tech.slashdot.org/story/21/03/04/2152239/windowscom-bitsquatting-hack-can-wreak-unknown-havoc-on-pcs

**Authentification** : vérifier l'identité d'une personne ou d'un ordinateur afin d'autoriser l'accès de cette entité à des ressources (systèmes, réseaux, applications...)
* facteur d'authentification
* authentification simple / forte (2+ facteurs) https://fr.wikipedia.org/wiki/Authentification_forte
* Bonnes pratiques :
  * http://stackoverflow.com/questions/549/the-definitive-guide-to-form-based-website-authentication
  * https://developer.mozilla.org/fr/Persona
  * http://fishbowl.pastiche.org/2004/01/19/persistent_login_cookie_best_practice/
  * http://www.sitepoint.com/strengthen-user-authentication-and-preserve-user-experience/
  * http://codingkilledthecat.wordpress.com/2012/09/04/some-best-practices-for-web-app-authentication/


* DDos https://tech.slashdot.org/story/19/06/12/1437252/telegrams-description-of-ddos-attack-is-the-best


**Identification** : connaître l'identité d'une entité alors que l'authentification permet de vérifier cette identité

* http://en.wikipedia.org/wiki/Login
* http://en.wikipedia.org/wiki/Secure_attention_key
* http://en.wikipedia.org/wiki/Self_Service_Password_Reset
* http://en.wikipedia.org/wiki/Dancing_pigs
* http://en.wikipedia.org/wiki/File:Identity-concept.svg


**Autorisation**

* +++ https://www.openpolicyagent.org/
**RBAC** Role-based access control https://en.wikipedia.org/wiki/Role-based_access_control


** Crypto **

* https://science.slashdot.org/story/20/11/10/1922225/computer-scientists-achieve-crown-jewel-of-cryptography



### DREAD Risk assessment model
https://en.wikipedia.org/wiki/DREAD:_Risk_assessment_model
* **D**amage - how bad would an attack be?
* **R**eproducibility - how easy is it to reproduce the attack?
* **E**xploitability - how much work is it to launch the attack?
* **A**ffected users - how many people will be impacted?
* **D**iscoverability - how easy is it to discover the threat?

### STRIDE
https://en.wikipedia.org/wiki/STRIDE_(security)
* **S**poofing of user identity
* **T**ampering
* **R**epudiation
* **I**nformation disclosure (privacy breach or data leak)
* **D**enial of service (D.o.S)
* **E**levation of privilege


## Bonnes pratiques

### sécurisation globale d'un ordi
* https://blog.keepersecurity.com/2016/12/20/security-life-hacks-for-the-new-year/
* https://github.com/drduh/OS-X-Yosemite-Security-and-Privacy-Guide

### Mots de passe
* 2023 https://palant.info/2023/01/30/password-strength-explained/
* http://blog.codinghorror.com/your-password-is-too-damn-short/
* https://thehackernews.com/2019/10/unix-bsd-password-cracked.html

## Attaques
* http://en.wikipedia.org/wiki/Session_hijacking


## Cas réels
* 2019 zoom
  * https://medium.com/bugbountywriteup/zoom-zero-day-4-million-webcams-maybe-an-rce-just-get-them-to-visit-your-website-ac75c83f4ef5
  * response https://blog.zoom.us/wordpress/2019/07/08/response-to-video-on-concern/
  * macOs update https://techcrunch.com/2019/07/10/apple-silent-update-zoom-app/
* https://www.offensive-security.com/reports/penetration-testing-sample-report-2013.pdf
Mots de passe sur post-its :
* http://tempsreel.nouvelobs.com/tech/20150410.OBS6850/tv5-monde-laisse-trainer-ses-mots-de-passe-devant-les-cameras.html
* https://twitter.com/mmu_man/status/586207516549328899/photo/1
Hardware
* http://macbidouille.com/news/2015/12/18/du-code-non-autorise-detecte-dans-le-firmware-de-firewall-juniper
* http://plaintextoffenders.com/post/51548148763/lemondefr-news-i-received-my-own-creds-in-plain

## Crypto
* mélange  http://en.wikipedia.org/wiki/Fisher-Yates_shuffle
* http://en.wikipedia.org/wiki/One-time_password
* hash chain  http://en.wikipedia.org/wiki/Hash_chain
* http://en.wikipedia.org/wiki/Initiative_For_Open_Authentication


## Erreurs simulables
* concours X
* http://en.wikipedia.org/wiki/Fisher-Yates_shuffle  /  http://www.robweir.com/blog/2010/02/microsoft-random-browser-ballot.html
* underhanded
  * https://underhandedcrypto.com/2015/03/07/announcing-the-underhanded-champs/
  * https://en.wikipedia.org/wiki/Underhanded_C_Contest
  * obfuscated https://www.ioccc.org/
* PIN number analysis http://www.datagenetics.com/blog/september32012/index.html


## anonymisation
* tails
* secure proxy https://shadowsocks.org/en/index.html


## Outils
* nessus http://www.tenable.com/products/nessus
* Nikto2 https://www.cirt.net/Nikto2
* https://www.sqreen.io/developers.html

### technos
* "an open standard for authorization " [[OAuth]]
* 

### matériel
* https://www.crowdsupply.com/xipiter/usbcondom
* https://www.crowdsupply.com/inverse-path/usb-armory

### logiciel
* ...

### saas
* https://stormpath.com/


## Réflexion
* Hedgehog-Based Authentication https://gizmodo.com/hedgehog-based-authentication-is-the-only-way-to-be-tru-1789245671



# À trier
* https://medium.freecodecamp.com/tor-signal-and-beyond-a-law-abiding-citizens-guide-to-privacy-1a593f2104c3#.izl1f7l07