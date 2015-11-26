https://github.com/shipitjs/shipit

utilise l'user "deploy" par défaut, mais peut être customisé pour chaque serveur.
```javascript
shipit.initConfig({
		local: {
			servers: [{
				host: 'localhost',
				user: 'offirmo'
			}],
		},
```

Il vaut mieux avoir activé le login ssh sans mote de passe ou sinon il faudra l'entrer une dizaine de fois :-)
* http://www.thegeekstuff.com/2008/11/3-steps-to-perform-ssh-login-without-password-using-ssh-keygen-ssh-copy-id/

```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub localhost                <-- useful for tests
ssh-copy-id -i ~/.ssh/id_rsa.pub <remote host>
```

