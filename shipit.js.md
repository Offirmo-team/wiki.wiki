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

### deploy
- :ballot_box_with_check: task `deploy:init`
  - :zap: Emit event `deploy`
- :ballot_box_with_check: task `deploy:fetch`
  - Create workspace.
  - Initialize repository.
  - Add git remote.
  - Fetch repository.
  - Checkout commit-ish.
  - Merge remote branch in local branch.
  - :zap: Emit event `fetched`
- :ballot_box_with_check: task `deploy:update`
  - Create and define release path.
  - Remote copy project.
  - :zap: Emit event `updated`
- :ballot_box_with_check: task `deploy:publish`
  - Update symlink.
  - :zap: Emit event `published`
- :ballot_box_with_check: task `deploy:clean`
  - Remove old releases.
  - :zap: Emit event `cleaned`
- :ballot_box_with_check: task `deploy:finish`
  - :zap: Emit event `deployed`

### rollback
- rollback:init
  - Define release path.
  - :zap: Emit event "rollback".
- deploy:publish
  - Update symlink.
  - :zap: Emit event "published".
- deploy:clean
  - Remove old releases.
  - :zap: Emit event "cleaned".
- rollback:finish
  - :zap: Emit event "rollbacked".


### pending
- pending:log
  - Log pending commits (diff between HEAD and currently deployed revision) to console.
