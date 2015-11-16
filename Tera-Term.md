Terminal pour Windows.

## Installation
...

### LogMeTT
...

## Configuration
Fichiers de conf : Attention au remapping transparent par windows !
```
C:\Users\<user>\AppData\Local\VirtualStore\Program Files (x86)\teraterm
```

### config clavier
Prendre une config perso !

## Macros

### connexion
vagrant
```
connect '127.0.0.1:2222 /ssh /user=vagrant /auth=publickey /keyfile=C:/Users/John/.vagrant.d/insecure_private_key'
```
raspberry pi
```
connect '128.0.3.199 /ssh /auth=password /user=pi /passwd=pi'
prompt="pi@raspberrypi-01"
```
machine linux
```
connect '192.168.56.100 /ssh /auth=password /user=offirmo /passwd=oooo'
prompt="offirmo@ubuntuserver7:"
wait prompt
sendln 'export DISPLAY=192.168.56.1:0'
```
openshift
```
connect 'main-catholicpickings.rhcloud.com /ssh /user=54d155ffe0b8cdbac1000018 /auth=publickey /keyfile=D:\Dropbox\Mineurs\Altesco\CatholicPickings\openshift.ppk'
```
boot2docker
```
connect '127.0.0.1:2022 /ssh /user=docker /auth=publickey /keyfile=D:\pageant\boot2docker.ppk'
```

### eclipse
bépo
```
wait prompt
sendln 'cd /work/misc/fr-dvorak-bepo-xkb-1.0rc2'
wait prompt
sendln 'clavier_bepo'
wait prompt
sendln 'cd ../eclipse'
wait prompt
sendln 'eclipse &'
```
azerty
```
wait prompt
sendln 'cd /work/misc/fr-dvorak-bepo-xkb-1.0rc2'
wait prompt
sendln 'setxkbmap fr'
wait prompt
sendln 'cd ../eclipse'
wait prompt
sendln 'eclipse &'
```

### webstorm
```
bépo
wait prompt
sendln 'cd /work/misc/fr-dvorak-bepo-xkb-1.0rc2'
wait prompt
sendln 'clavier_bepo'
wait prompt
sendln 'cd /work/bin/WebStorm-135.1063/bin'
wait prompt
sendln 'webstorm.sh'
```

### node
```
sendln '# setting up node...'
wait prompt
;node_version="stable"
node_version="0.10.32"
nave_init_command="nave.sh use "
strconcat nave_init_command node_version
sendln nave_init_command
wait prompt
node_path_init_command="export NODE_PATH=$NODE_PATH:/home/offirmo/.nave/installed/"
strconcat node_path_init_command node_version
strconcat node_path_init_command "/lib/node_modules"
sendln node_path_init_command
wait prompt
sendln 'setup_git.sh'
wait prompt
sendln 'cd /work/www'
```


### à trier
```
connect '192.168.56.100 /ssh /auth=password /user=offirmo /passwd=oooo'
connect 'ec2-xyz.eu-west-1.compute.amazonaws.com /ssh /user=ubuntu /auth=pageant'
```

```
prompt='toto'
sendln 'abc'
wait prompt
```

```
wait prompt
sendln 'setup_git.sh'
wait prompt
sendln 'cd /work/shell'
```

devdocs (voir aussi [[rvm]])
```
sendln '# setting up devdocs...'
settitle 'devdocs'
wait prompt
sendln 'rvm use 2.1.2'
wait prompt
sendln 'cd /work/www/devdocs'
wait prompt
sendln 'rackup'
wait prompt
```

```
wait prompt
sendln 'cd online-adventur.es'
wait prompt
sendln 'export MANDRILL_API_KEY=...'
wait prompt
sendln 'git status'