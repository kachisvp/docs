# Mac_AWSCLI.md

## requirements

- AWSCDK_Bootstrap.md
- Mac_Terminal.md
- Mac_Git.md
- Mac_Node.md

## install

### AWS CLI

Terminalを開き、以下のコマンドを実行

```
cd ~
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
# [Password:]が表示されたら、Macのログインパスワードを入力
sudo installer -pkg ./AWSCLIV2.pkg -target /
which aws
aws --version
rm -f AWSCLIV2.pkg
```

> 以下が表示されること

```
# sudo installer -pkg ./AWSCLIV2.pkg -target /
installer: The install was successful.
# which aws
/usr/local/bin/aws
# aws --version
aws-cli/<<_version_>> Python/<<_version_>> Darwin/<<_version_>> exe/arm64
```

### npm

Mac_Node.mdにてインストール済み

### aws configure

**アクセスキーは`~/.aws/credentials`に平文で保存されるため、Mac本体の[FileVault]を有効にし、ファイルを他者と共有しないこと**

Terminalを開き、以下のコマンドを実行

```
aws configure
AWS Access Key ID [None]: <<_access_key_>>
AWS Secret Access Key [None]: <<_secret_access_key_>>
Default region name [None]: ap-northeast-1
Default output format [None]: json
Configure AWS skills and the AWS MCP server for your AI coding agent(s)? [y/n/never]: n
```

以下のコマンドで設定を確認

```
aws configure list
aws sts get-caller-identity
```

> 設定が表示されること

### FileVault

[System Settings] > [Privacy & Security] > [FileVault]を選択

> [FileVault]のスイッチがオンになっていること

オフの場合は、スイッチをオンにし、画面の指示に従って有効化する

Terminalを開き、以下のコマンドでも確認できる

```
fdesetup status
```

> [FileVault is On.]が表示されること

## commands

Terminalを開き、以下のコマンドを実行

```
# アップデート（再インストールで最新版になる）
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg ./AWSCLIV2.pkg -target /
rm -f AWSCLIV2.pkg
```
