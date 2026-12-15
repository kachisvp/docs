# Mac_Git.md

## requirements

- Mac_Terminal.md
- Mac_Homebrew.md

## install

**Command Line Tools付属のGit（Apple Git）はバージョンが古いため、Homebrewで最新版をインストールする**

Terminalを開き、以下のコマンドを実行

```
brew update && brew upgrade
brew install git
# HomebrewのGitを優先させるため、Terminalを開き直すか以下を実行
hash -r
git --version
which git
```

> 以下が表示されること

```
# git --version
git version <<_version_>>
# which git
/opt/homebrew/bin/git
```

## settings

Terminalを開き、以下のコマンドを実行

```
# user
git config --global user.name "<<_git_user_name_>>"
git config --global user.email "<<_git_user_email_>>"

# branch settings
git config --global init.defaultBranch main

# confirm settings
git config --global --list
```

> 以下が表示されること

```
user.name=<<_git_user_name_>>
user.email=<<_git_user_email_>>
init.defaultbranch=main
```

### 認証情報の保存先

Terminalを開き、以下のコマンドを実行

```
git config --show-origin credential.helper
```

> 以下が表示されること

```
file:/opt/homebrew/etc/gitconfig        osxkeychain
```

**認証情報はMacの[キーチェーン]に暗号化して保存されるため、追加の設定は不要**

## commands

Terminalを開き、以下のコマンドを実行

```
git clone https://git-codecommit.ap-northeast-1.amazonaws.com/v1/repos/<<_repository_>>
git clone codecommit::ap-northeast-1://<<_repository_>>
```
