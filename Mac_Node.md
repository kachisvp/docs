# Mac_Node.md

## requirements

- Mac_Terminal.md
- Mac_Homebrew.md

## install

**nvmのインストーラーは`~/.zshrc`が存在する場合に設定を追記するため、事前にMac_Terminal.mdで`~/.zshrc`を作成しておくこと**

Terminalを開き、以下のコマンドを実行

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
cat ~/.zshrc
source ~/.zshrc
nvm --version

nvm install 24
nvm use 24
nvm alias default 24

# npm自身のinstallはglobal installする。
npm i -g npm@latest

node --version
npm --version
which node
which npm
```

> 以下が表示されること

```
# cat ~/.zshrc（末尾に以下が追記されていること）
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
# nvm --version
0.40.4
# node --version
v24.24.0
# npm --version
12.2.3
# which node
/Users/<<_mac_username_>>/.nvm/versions/node/v24.24.0/bin/node
# which npm
/Users/<<_mac_username_>>/.nvm/versions/node/v24.24.0/bin/npm
```

## notes

- Homebrewの`node`と併用するとPATHが競合するため、`brew install node`は実行しないこと
