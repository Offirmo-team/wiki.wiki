{| class="wikitable alternance centre"
```bash
|-
|
! scope="col" | [[vmware server]]
! scope="col" | [[VirtualBox]]
! scope="col" | [[AWS]]
|-
! scope="row" rowspan="4" | Préparation
| colspan="2" align="center" | Repérer si sa machine possède la capacité VT-x, l'activer si c'est possible.
| -
|-
| align="center" | [[installation vmware|vmware server#Installation]] ([https://my.vmware.com/web/vmware/details/server202/dCpiZCVqdGJkZWRq telech.])
| align="center" | [[installation VirtualBox|VirtualBox#Installation]] ([https://www.virtualbox.org/wiki/Downloads telech.])
| align="center" | [[Création de compte AWS]]
|-
| colspan="3" | Choisir son Ubuntu server :
```
* version : dernière LTS recommandée
* 32 ou 64 bits : 64 bits recommandé si possible
```bash
|-
| colspan="2" align="center" | [http://www.ubuntu.com/server télécharger l'image disque correspondante]
| [http://alestic.com/ choisir l'AMI correspondante]
|-
! scope="row" rowspan="4" | Installation de l'OS (base)
| [[Création d'une machine virtuelle Ubuntu sous vmware server]]
| [[Création d'une machine virtuelle Ubuntu sous VirtualBox]]
| rowspan="4" | [[Création d'une instance Ubuntu sur AWS EC2]]
|-
| colspan="2" align="center" | [[Installation d'Ubuntu 12.04 pour une machine virtuelle]]<br/>
```
(périmé, pour info : [[Installation d'Ubuntu 10.04 pour une machine virtuelle]])
```bash
|-
| align="center" | [[Finalisations vmware server pour Ubuntu]]
| align="center" | [[Finalisations virtualbox pour Ubuntu]]
|-
| colspan="2" align="center" | [[Activation de l'interface réseau host-only de la machine virtuelle]]
|-
! scope="row" rowspan="2" | Installation de l'OS (suite)
| colspan="3" align="center" | [[Amorçage d'un serveur Ubuntu avec puppet]]
|-
| colspan="2" align="center" | [[Partage samba entre la machine hôte et la machine virtuelle]]<br/>
```
[[Clavier bépo]], [[Installation d'eclipse|bépo]]
```bash
| TODO
|}
```
Si besoin, réviser [[administration unix]].

## Choix de l'OS
On va partir sur une distribution [[Ubuntu serveur]]. Cette distribution est tout à fait convenable, couramment utilisée en production, et on peut bénéficier d'un support pro si nécessaire.

On choisira par contre une version "*long time support*" (LTS), les versions "latest" d'ubuntu étant plus instables.


## vmware ou virtualbox ?

```bash
{| class="wikitable alternance centre"
|+ Avantages et inconvénients
|-
|
! scope="col" | [[vmware server]]
! scope="col" | [[VirtualBox]]
|-
! scope="row" | Avantages
|
```
* Fonctionne parfaitement
* avoir < vmware > sur le CV est utile
* headless
* ...
```bash
|
```
* libre et gratuit
* support et communauté
* ...
```bash
|-
|-
! scope="row" | Inconvénients
|
```
* interface difficile d'accès (navigateur + restrictions)
* n'est plus maintenu
* additions/vmware tools ininstallables sur les distribs récentes
* ...
```bash
|
```
* pas headless
* pas fichu d'avoir un moyen simple d'éteindre la machine (ok sous vmware)
* refuse de démarrer si on a désactivé une interface réseau physique que la vm utilise en bridge (ok sous vmware)
* a l'air d'avoir pas mal de bugs (à voir sur long terme)
* ...
```bash
|}