Voir aussi [[linux]], [[windows#dev env]]

## shell

### prezto
http://jeromedalbert.com/migrate-from-oh-my-zsh-to-prezto/
```bash
sudo apt-get install zsh
zsh
git clone --recursive https://github.com/sorin-ionescu/prezto.git "${ZDOTDIR:-$HOME}/.zprezto"
setopt EXTENDED_GLOB
for rcfile in "${ZDOTDIR:-$HOME}"/.zprezto/runcoms/^README.md(.N); do
  ln -s "$rcfile" "${ZDOTDIR:-$HOME}/.${rcfile:t}"
done
chsh -s /bin/zsh
zsh
vim ~/.zpreztorc
```

### nvm


### node global modules
```bash
npm install -g diff-so-fancy  https://github.com/so-fancy/diff-so-fancy
git config --global pager.diff "diff-so-fancy | less --tabs=2 -RFX"
git config --global pager.show "diff-so-fancy | less --tabs=2 -RFX"
```

## apps cross-platform

http://www.gitkraken.com/download
