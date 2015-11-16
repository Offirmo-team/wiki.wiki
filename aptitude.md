**aptitude** est une surcouche d' [[apt]]. **Vu que cette surcouche apporte peu par rapport à apt brut, son utilisation est déconseillée.**

http://doc.ubuntu-fr.org/aptitude

## Présentation

## Utilisation
Mise à jour des listes de paquets
```bash
sudo aptitude update
```

Installation d'un paquet
```bash
sudo aptitude install <paquet>
```

Mise à jour des paquets qui en ont besoin :
```bash
sudo aptitude safe-upgrade
* ou bien *
sudo aptitude upgrade
```

Suppression d'un paquet :
```bash
sudo aptitude remove <paquet>
ou bien, avec retrait de plus de data :
sudo aptitude purge <paquet>