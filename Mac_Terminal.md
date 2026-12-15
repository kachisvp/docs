# Mac_Terminal.md

## requirements

- Mac.md

## open Terminal

[Command + Space]を押下し、[Spotlight]で以下を入力して[Return]を押下

```
Terminal
```

> Terminalが起動すること

**以降の手順書の「Terminalを開き」はこの操作を指す**

## confirm

Terminalを開き、以下のコマンドを実行

```
sw_vers
uname -m
echo $SHELL
```

> 以下が表示されること

```
# sw_vers
ProductName:            macOS
ProductVersion:         <<_macos_version_>>
BuildVersion:           <<_macos_build_version_>>
# uname -m
arm64
# echo $SHELL
/bin/zsh
```

## settings

### [~/.zshrc]を作成し、llエイリアスを設定

Terminalを開き、以下のコマンドを実行

```
touch ~/.zshrc
echo -e '\n# alias settings' >> ~/.zshrc
echo "alias ll='ls -laF'" >> ~/.zshrc
source ~/.zshrc
cat ~/.zshrc
ll ~/.zshrc
```

> 以下が表示されること

```
# cat ~/.zshrc
# alias settings
alias ll='ls -laF'
# ll ~/.zshrc
ex) -rw-r--r--  1 <<_mac_username_>>  staff  36 <<_date_>> /Users/<<_mac_username_>>/.zshrc
```

### [~/update.command]を作成

Terminalを開き、以下のコマンドを実行

```
touch ~/update.command
echo 'brew update' >> ~/update.command
echo 'brew upgrade' >> ~/update.command
echo 'brew list' >> ~/update.command
echo 'brew doctor' >> ~/update.command
echo 'brew cleanup' >> ~/update.command
chmod +x ~/update.command
cat ~/update.command
ll ~/update.command
```

> 以下が表示されること

```
# cat ~/update.command
brew update
brew upgrade
brew list
brew doctor
brew cleanup
# ll ~/update.command
ex) -rwxr-xr-x  1 <<_mac_username_>>  staff  176 <<_date_>> /Users/<<_mac_username_>>/update.command
```

### ログイン時に[update.command]を実行

左上の[Apple menu] > [System Settings...] > [General] > [Login Items & Extensions]を押下
上部の[Open at Login]左下の[+]を押下
左側の[_mac_username_] > [~/update.command]を選択 > [Open]を押下

## commands

Terminalを開き、以下のコマンドを実行

```
# 設定ファイルの再読み込み
source ~/.zshrc

# 設定ファイルの確認
cat ~/.zshrc
cat ~/.zprofile
```

## notes

- Ubuntuの`~/.bashrc`に相当するファイルは`~/.zshrc`
- Homebrewの設定はログイン時に読み込まれる`~/.zprofile`に記述する（Mac_Homebrew.md）
- [Finder]で隠しファイル（`.zshrc`等）を表示するには[Command + Shift + .]を押下
