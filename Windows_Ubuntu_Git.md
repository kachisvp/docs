# Windows_Ubuntu_Git.md

## requirements

- Windows_Ubuntu.md

## install

Ubuntuを開き、以下のコマンドを実行

```
sudo apt update && sudo apt upgrade -y
sudo apt install git
git --version
```

> 以下が表示されること

```
git version 2.43.0
```

## settings

Ubuntuを開き、以下のコマンドを実行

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

## commands

Ubuntuを開き、以下のコマンドを実行

```
git clone https://git-codecommit.ap-northeast-1.amazonaws.com/v1/repos/<<_repository_>>
git clone codecommit::ap-northeast-1://<<_repository_>>
```
