Voir aussi [[Installation d'un serveur ubuntu sous vmware]]

## paquets
```bash
sudo apt-get update
sudo apt-get upgrade
```

Vérif paquets mal installés :
```bash
dpkg --audit
```

## Ruby

### RVM
Be sure to get head often as rvm development happens fast, you can do this by running 'rvm get head' followed by 'rvm reload' or opening a new shell

```bash
sudo rvm get head
```
ou rvm update ? Besoin sudo ? pas clair http://rvm.beginrescueend.com/rvm/upgrading/
```bash
rvm reload
```

### Gemmes
Attention ! Ne surtout pas utiliser sudo http://rvm.beginrescueend.com/rubies/rubygems/
```bash
gem update
```

## Autres