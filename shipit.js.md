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



## Workflow tasks

- deploy
  - deploy:init
    - Emit event "deploy".
  - deploy:fetch
    - Create workspace.
    - Initialize repository.
    - Add remote.
    - Fetch repository.
    - Checkout commit-ish.
    - Merge remote branch in local branch.
    - Emit event "fetched".
  - deploy:update
    - Create and define release path.
    - Remote copy project.
    - Emit event "updated".
  - deploy:publish
    - Update symlink.
    - Emit event "published".
  - deploy:clean
    - Remove old releases.
    - Emit event "cleaned".
  - deploy:finish
    - Emit event "deployed".
- rollback
  - rollback:init
    - Define release path.
    - Emit event "rollback".
  - deploy:publish
    - Update symlink.
    - Emit event "published".
  - deploy:clean
    - Remove old releases.
    - Emit event "cleaned".
  - rollback:finish
    - Emit event "rollbacked".
- pending
  - pending:log
    - Log pending commits (diff between HEAD and currently deployed revision) to console.
