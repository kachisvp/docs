# Mac_Homebrew.md

UbuntuのAPTに相当するパッケージマネージャーとして、Homebrewをインストールする

## requirements

- Mac_Terminal.md

## install

### Command Line Tools

Terminalを開き、以下のコマンドを実行

```
xcode-select --install
```

[コマンドライン・デベロッパツールをいますぐインストールしますか？]が表示されたら、[インストール]を押下
[使用許諾契約]が表示されたら、[同意する]を押下

> [ソフトウェアがインストールされました。]が表示されたら、[完了]を押下

Terminalを開き、以下のコマンドを実行

```
xcode-select -p
git --version
```

> 以下が表示されること

```
# xcode-select -p
/Library/Developer/CommandLineTools
# git --version
git version <<_version_>> (Apple Git-<<_version_>>)
```

### Homebrew

Terminalを開き、以下のコマンドを実行

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
# [Password:]が表示されたら、Macのログインパスワードを入力
# [Press RETURN/ENTER to continue or any other key to abort:]が表示されたら、[Return]を押下
```

> 以下が表示されること

```
==> Installation successful!
...
==> Next steps:
- Run these commands in your terminal to add Homebrew to your PATH:
    echo >> /Users/<<_mac_username_>>/.zprofile
    echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/<<_mac_username_>>/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv)"
```

Terminalを開き、以下のコマンドを実行

```
cat ~/.zprofile
echo -e '\n# homebrew settings' >> ~/.zprofile
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
cat ~/.zprofile
source ~/.zprofile

brew --version
which brew
```

> 以下が表示されること

```
# brew --version
Homebrew <<_version_>>
# which brew
/opt/homebrew/bin/brew
```

## commands

Terminalを開き、以下のコマンドを実行

```
# Ubuntuの[sudo apt update && sudo apt upgrade -y]に相当
brew update && brew upgrade

# インストール済みパッケージの一覧
brew list

# 環境の診断
brew doctor

# 不要なファイルの削除
brew cleanup
```
