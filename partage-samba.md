### partage de dossier avec windows
Le système de fichiers linux étant plus puissant que le système windows, il est préférable que linux soit serveur, car sinon des outils linux ne fonctionneront pas.

Il faut commencer par installer les packets *samba*

Puis, créer le dossier à partager:
```
sudo mkdir /srv/dev
```
Créer un utilisateur samba correspondant à l'utilisateur **linux** : (mais le mdp peut être n'importe quoi, ex' "vagrant")
```
sudo smbpasswd -a vagrant
```
Ensuite, il faut éditer le fichier de config
```
sudo vi /etc/samba/smb.conf
```
et ajouter à la fin :
```
[work]
   path = /home/vagrant/work
   available = yes
   browseable = yes
   public = no
   writable = yes
   valid users = vagrant
   create mask = 0755
   directory mask = 0755
   comment = Samba virtual machine share
```
Plus qu'à se connecter depuis windows avec outils -> connecter un serveur réseau
* serveur : *\\192.168.88.88\work*
* "se connecter avec des informations diférentes"
* valider
* infos de connection demandées : mettre user/pwd précédemment créés.

http://www.michel-eudes.net/blog/index.php?2007/03/09/29-faire-fonctionner-samba-sous-ubuntu