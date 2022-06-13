Voir aussi [[serveur]], [[administration unix]], [[unix]], [[maintenance linux]], [[debian]], [[Ubuntu]], [[Raspbian]]


## Introduction
* distrib https://distrowatch.com/dwres.php?resource=major
  * http://staging.computerworld.in/interview/clement-lefebvre-man-behind-linux-mint


## Bases

### signaux
http://man7.org/linux/man-pages/man7/signal.7.html

### Appels système
http://blog.packagecloud.io/eng/2016/04/05/the-definitive-guide-to-linux-system-calls/


## Commandes

### su sudo
Bon récapitulatif http://askubuntu.com/questions/376199/sudo-su-vs-sudo-i-vs-sudo-bin-bash-when-does-it-matter-which-is-used


## Fonctions avancées

### remote display

http://www.techotopia.com/index.php/Displaying_Ubuntu_Linux_Applications_Remotely_(X11_Forwarding)

D'abord ***débloquer nolisten tcp*** sur le serveur

Puis soit
```bash
ssh -Y
ssh -X
```

ou soit
```bash
ssh ...
export DISPLAY
```

### xvfb - X virtual frame buffer
TODO

### tmux - terminal multiplexing
TODO https://github.com/tmuxinator/tmuxinator

### DTrace
http://www.brendangregg.com/blog/2016-10-27/dtrace-for-linux-2016.html