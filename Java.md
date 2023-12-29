Voir aussi [[Ubuntu]], [[eclipse]]

## Introduction

Advocacy
* 2023 https://digma.ai/blog/25-reasons-java-is-still-around-in-2023/
* 2020 https://blogs.oracle.com/javamagazine/the-top-25-greatest-java-apps-ever-written https://blogs.oracle.com/javamagazine/the-code-underpinning-the-brazilian-healthcare-system-and-other-world-changing-java-applications
* 2018 https://allegro.tech/2018/05/From-Java-to-Kotlin-and-Back-Again.html
* http://www.infoq.com/articles/javaone2013-roundup
* http://www.wired.com/wiredenterprise/2013/09/the-second-coming-of-java/


## Installation

### MacOS
* brew `brew cask xxx`
* jenv http://www.jenv.be/
```bash
echo 'export PATH="$HOME/.jenv/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(jenv init -)"' >> ~/.bash_profile
jenv enable-plugin export
jenv enable-plugin maven

jenv versions
jenv global ...
```

### Ubuntu

#### fichiers
* https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get
* http://askubuntu.com/questions/48468/how-do-i-install-java

openjdk est ***supposé*** être juste un build open-source de la même machine virtuelle que la distrib de Sun
```shell
sudo apt-get install openjdk-8-jre
sudo apt-get install openjdk-8-jdk
```

Mais il semble qu'il y ait des bugs et certains softs exigent le jre de sun (cf. http://superuser.com/questions/614960/how-to-fix-font-anti-aliasing-in-intellij-idea-when-using-high-dpi)
Oracle JDK :
* manuelle http://www.java.com/fr/download/help/linux_x64_install.xml
* paquet http://www.enqlu.com/2014/03/how-to-install-oracle-java-78-jdk-and.html
```bash
sudo apt-get install python-software-properties
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
sudo update-alternatives --config java
```

Comment switcher si besoin : http://askubuntu.com/questions/21131/how-to-correctly-remove-openjdk-openjre-and-set-sunjdk-sunjre-as-default
```bash
sudo apt-get remove default-jre default-jre-headless openjdk-6-jre openjdk-6-jre-headless openjdk-7-jre openjdk-7-jre-headless
```

Install non interactive (voir aussi [[apt]]): https://gist.github.com/r3b/e6f5bd553f97f38ffd8e

#### environnement
Quelques variables d'environnement, qui ne sont évidemment jamais bien mises :
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-oracle/jre
export PATH=$PATH:$JAVA_HOME/bin
```

### Windows
http://www.oracle.com/technetwork/java/javase/downloads/index.html

#### environnement
Quelques variables d'environnement, qui ne sont évidemment jamais bien mises :
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-oracle/jre
export PATH=$PATH:$JAVA_HOME/bin
```


## Invocation

### sélection de la JVM
...

### options
Vérifier les options par défaut de la machine virtuelle :
```bash
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintFlagsFinal -version
```

Contraindre/autoriser la conso mémoire
```bash
... TODO
```

* http://java.sun.com/performance/reference/whitepapers/tuning.html

## à trier
...
