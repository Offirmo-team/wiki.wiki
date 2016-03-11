Voir aussi [[VirtualBox]], [[Serveur]], [[puppet]], [[jenkins]], [[docker]]...

http://www.vagrantup.com/

Voir aussi outils liés :
* https://www.packer.io/


## Introduction
*"Vagrant is an helper installation program that will create for you a complete configured virtualized server. It uses a simple Ruby file as its configuration in order to produce reproducible images of your server. When you want to send a server to your coworkers, you only send this file. When you want to create a new server with some preinstalled tools, you just edit the configuration file."*

* https://www.vagrantup.com/docs/getting-started/
* https://www.vagrantup.com/docs/

* Intro toute simple : http://pem-musing.blogspot.fr/2014/04/virtualize-your-servers.html
  * la suite http://pem-musing.blogspot.fr/2014/04/fill-up-your-servers-automatically-with.html

## Utilisation

### création
```bash
mkdir ...
cd ...
vagrant init
```
Éditer le vagrantfile, puis :

```bash
vagrant up
reprovisionner :
vagrant reload --provision
```


```bash
vagrant ssh
vagrant halt
vagrant reload
```

```bash
vagrant destroy
```

### Choisir une box
Ubuntu officielles : https://vagrantcloud.com/ubuntu

### vagrantfile
TODO
```bash
 config.ssh.forward_agent = true
 config.ssh.forward_x11 = true
```

#### inline bash script

```bash
  #+ Shell provisionning
  #+
  $script = <<SCRIPT

# REM : run as root on the vagrant machine
cd /vagrant;
echo "Hello from inline script !"
echo "* current ENV"
echo "  - BASH_SUBSHELL = $BASH_SUBSHELL"
echo "  - BASH_SOURCE   = $BASH_SOURCE"
echo "  - whoami        = `whoami`"
echo "  - pwd           = `pwd`"
echo "  - LANG          = `echo $LANG`"
echo "  - LC_ALL        = `echo $LC_ALL`"
echo "inline script done !"
SCRIPT

  config.vm.provision "shell", inline: $script
```


### provisioning
* shell http://docs.vagrantup.com/v2/provisioning/shell.html

#### paquets pour X client
http://doc.ubuntu-fr.org/installation_minimale
```bash
sudo apt-get install gdm gnome-core xfonts-base
```

### lancement
http://stackoverflow.com/questions/20094118/ssh-into-vagrant-with-x-server-set-up
```bash
vagrant -Y ssh
```


## Avancé

### [[Hyper-V]] sous [[Windows]]
http://docs.vagrantup.com/v2/hyperv/index.html


## À trier
* https://github.com/scotch-io/scotch-box
* https://scotch.io/tutorials/getting-started-with-vagrant-push
* http://blog.scottlowe.org/2015/02/10/using-docker-with-vagrant/