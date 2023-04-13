Voir aussi [[serveur]], [[smtp]]...

## Introduction
Attention au SPAM ! https://it.slashdot.org/story/22/04/18/2128252/americans-are-drowning-in-spam


## Futur
* https://9to5mac.com/2022/02/25/mimestram-gmail-app-macos-hands-on/
* Superhuman https://techcrunch.com/2019/06/27/my-six-months-with-30-month-email-service-superhuman/
* Newton https://newtonhq.com/
* 2019 https://www.fastcompany.com/90260656/beyond-gmail-the-new-race-to-reinvent-your-inbox
* 2019 https://tech.slashdot.org/story/19/06/21/2233229/should-slack-like-chat-clients-replace-email

### Rétrospective / disruption
* 2023 https://fullystacked.net/posts/modern-html-email/
* 2022 https://apple.slashdot.org/story/22/06/07/1511252/apple-is-finally-adding-some-of-gmails-best-features-to-its-own-email-apps
* 2022 https://it.slashdot.org/story/22/04/18/2128252/americans-are-drowning-in-spam
* 2022 https://www.producthunt.com/posts/inbox-shield-by-leave-me-alone
* replace https://parcel.io/
* 2021 modèle économique? https://www.gated.com/
* 2021 https://slashdot.org/story/21/08/09/2121239/what-are-stores-even-thinking-with-all-these-emails
* 2021 https://simonandrews.ca/articles/how-to-set-up-spf-dkim-dmarc https://www.alexblackie.com/articles/email-authenticity-dkim-spf-dmarc/
* https://slashdot.org/story/21/06/30/2212236/ibms-18-month-company-wide-email-system-migration-has-been-a-disaster
* https://it.slashdot.org/story/21/03/02/1630253/email-is-making-us-miserable
* I've come to realise that unblocking others should be a fundamental developer principle. Huge boost to org productivity.
* 2021 https://vishnugopal.com/2021/05/20/saying-goodbye-to-hey-com/
* unsubscribe
* categories
* email management disorder https://goomics.net/26/
* https://tech.slashdot.org/story/22/02/25/1312216/uk-social-media-users-could-get-power-to-block-anonymous-accounts


## Sécurité
* https://therecord.media/gmail-deploys-support-bimi-security-standard/
* https://www.socinvestigation.com/what-are-spf-dkim-and-dmarc-protection-against-spoofing-and-phishing/



## éléments

### adresse électronique
Incroyablement compliqué. Pas de regexp réellement valide.
* https://en.wikipedia.org/wiki/Email_address (avec exemples)

Du coup, normalization possible:
* https://gitlab.com/ktsabolov/email-normalize
* https://github.com/johnotander/normalize-email


## Envoi de courriels
* 2023 https://blog.bityard.net/articles/2023/January/various-ways-of-sending-mail-via-smtp
* http://stackoverflow.com/questions/12709239/again-sending-mail-through-php-from-an-ec2-instance/12945781#comment17562829_12945781
* http://mandrill.com/features/
  * en node.js http://dev-blog.cloud-spinners.com/2014/03/sending-and-receiving-email-using.html


## Réception de courriels
??


## Contenu

### Conception

newsletter litmus : http://litmus.com/subscribe
* https://litmus.com/blog/how-to-write-the-perfect-subject-line-infographic/subject-line-infographic
* https://litmus.com/blog/a-guide-to-animated-gifs-in-email
* https://litmus.com/blog/25-days-of-inspirational-emails
* formulation http://blog.boomerangapp.com/2016/02/7-tips-for-getting-more-responses-to-your-emails-with-data/

Test
* +++ http://www.boomeranggmail.com/respondable/

### technique

Can I use?
* https://templates.mailchimp.com/resources/email-client-css-support/
* https://caniuse.email/

Techniques
* http://www.alsacreations.com/tuto/lire/1533-un-e-mail-en-html-responsive-multi-clients.html
* http://designfestival.com/how-to-test-your-html-email-newsletter-before-you-hit-send/
* http://fr.blog.doodle.com/2012/09/27/doodle-passe-au-html/
  * http://www.campaignmonitor.com/guides/coding/guidelines/
  * http://mailchimp.blogs.com/blog/2006/01/im_a_web_design.html
* détection https://howtotarget.email/
* dark mode (2021) https://www.litmus.com/blog/the-ultimate-guide-to-dark-mode-for-email-marketers/

Outils
* https://documentation.mjml.io/
* https://litmus.com
* http://mailin.io/
* [[mandrill]]

Templates / frameworks
* Template fiable ? : http://tedgoas.github.io/Cerberus/
* https://litmus.com/blog/go-responsive-with-these-7-free-email-templates-from-stamplia
* http://team-email.co.uk/crowder/
* http://blog.mailgun.com/transactional-html-email-templates/
* https://github.com/bevacqua/campaign
* https://github.com/SparkPost/heml



## SPAM
http://www.dmarc.org/

éviter le classement en spam
![capture2014-10-23_1546_36001](https://cloud.githubusercontent.com/assets/603503/11169484/e7695316-8bb9-11e5-9446-17e4cb5de6a6.png)

* Instructions pour les expéditeurs de messages en masse https://support.google.com/mail/answer/81126
* http://wpformation.com/newsletters-ne-finissent-en-spam
* outil de validation
  * http://www.mail-tester.com/
  * http://www.emaillistverify.com/



## à trier

IMAP servers
* http://www.dovecot.org/

lien web vers mail https://mailtolink.me/

