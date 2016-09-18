Voir aussi [[linux]], [[windows#dev env]], [[Environnement de dev open source virtualisé (VOSDE)]], [[Webstorm]]

## polices
* Powerline https://github.com/powerline/fonts/
* Input (configurer : "source code pro style") http://input.fontbureau.com/download/

## TOTEST
* https://github.com/typicode/hotel

## shell
https://developer.atlassian.com/blog/2016/02/best-way-to-store-dotfiles-git-bare-repo/

### prezto
http://jeromedalbert.com/migrate-from-oh-my-zsh-to-prezto/
```bash
sudo apt-get install zsh
zsh  <-- répondre "quit and do nothing" si 1er lancement !!!
git clone --recursive https://github.com/sorin-ionescu/prezto.git "${ZDOTDIR:-$HOME}/.zprezto"
setopt EXTENDED_GLOB
for rcfile in "${ZDOTDIR:-$HOME}"/.zprezto/runcoms/^README.md(.N); do
  ln -s "$rcfile" "${ZDOTDIR:-$HOME}/.${rcfile:t}"
done

# éventuellement :
chsh -s /bin/zsh
zsh
vim ~/.zpreztorc
```

### rvm
https://rvm.io/
```bash
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
curl -sSL https://get.rvm.io | bash -s stable
```
### nvm
`curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh | bash`

### node global modules
```bash
npm install -g diff-so-fancy  https://github.com/so-fancy/diff-so-fancy
git config --global pager.diff "diff-so-fancy | less --tabs=2 -RFX"
git config --global pager.show "diff-so-fancy | less --tabs=2 -RFX"
```

### ubuntu-make
* https://github.com/ubuntu/ubuntu-make
* ++ https://wiki.ubuntu.com/ubuntu-make
```bash
sudo apt install -y  ubuntu-make
umake ide webstorm
```

### accessoires
* https://justgetflux.com/linux.html
```bash
sudo apt-get install workrave     <-- 
```

## apps cross-platform

http://www.gitkraken.com/download
*